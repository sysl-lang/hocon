# hocon

[HOCON](https://github.com/lightbend/config/blob/main/HOCON.md), read into a tree that remembers
where every value was written, for sysl.

A program that reads a configuration file to *check* it — a manifest, a board description — has to
point at the line that is wrong. Every value and every key in the tree this package answers carries
its `Span`, and a refusal is a `sh.sysl.parsing.Diagnostic`, so both are reported the way the sysl
compiler reports its own errors:

```
error: expected ',' or a new line after the value of `pin`
 --> board.hocon:4:23
  |
4 |     pin = GP16 colour = red
  |                       ^ found `=`
```

## Using it

```hocon
dependencies {
  hocon { git = "github.com/sysl-lang/hocon", version = "0.3.10" }
}
```

The module is `sh.sysl.hocon`. Naming the coordinate is enough to import `sh.sysl.parsing` too, which
a caller needs for `Source` and `Diagnostic`.

```sysl
import sh.sysl.hocon.*
import sh.sysl.parsing.source_of

main()
    val text = "led { pin = 16, color = green }\nd1 = ${led} { label = \"D1\" }"
    val src = source_of("board.hocon", text)

    parse(src) match
        Ok(doc) ->
            val d1 = doc.root.get("d1").unwrap()

            println(d1.get("color").unwrap().as_text())        // Some(green)
            println(src.locate(d1.get("pin").unwrap().span.start))  // 1:13, where 16 was written
        Err(d) -> println(d.render(src))
```

## The tree

- `Value { span, kind }`, where `kind` is `Obj(fields)`, `Arr(items)`, `Str(s)` (quoted), `Word(s)`
  (unquoted), `Int(n, written)`, `Real(x, written)`, `Bool(b)` or `Null`. A bare word that is a JSON
  number is a number; `1.0.0` and `0x10` are words. **A number keeps the text it was written as**:
  `0.10` is the real 0.1 and still `0.10`, and an integer too wide for a `long` keeps every digit.
- `Field { key, key_span, value, implied }`. `implied` marks an object a dotted key made (`a` in
  `a.b = 1`).
- `get`, `field`, `at("a.b.c")`, `fields`, `keys`, `items`, `is_obj`, `is_arr`, `is_null`,
  `kind_name` (`"an object"`, for a message).
- Scalars, each `None` where the value is not one: `as_text` (a string, quoted or not), `as_quoted`
  (a quoted string only), `as_word` (an unquoted value as written: a word, a number, `null`),
  `as_scalar` (any scalar as written, `true` and `false` included), `scalar_at(key)`, `as_long`,
  `as_real`, `as_bool`.
- `as_text_list` (an array of strings and words, as their texts), `flags` (an object's boolean fields,
  in order), and `object_of(pairs)` to build an object.
- `Document { root, repeats }`. HOCON lets a name be written twice — objects merge, a later plain
  value replaces — so that is not an error here. Every name the document wrote out twice is
  recorded as a `Repeat { path, first, again }`, for a format that wants it to be one.
- `render(v)` writes a value back as HOCON that reads to the same tree, and `same(a, b)` compares two
  trees ignoring spans.

## The environment

A setting is often written with a default and a variable that overrides it, or names a secret that is
only in the environment:

```hocon
port = 8080
port = ${?PORT}
url  = ${DATABASE_URL}
```

This package reads no environment by itself. `parse_with(src, given)` is `parse` with a function that
is asked for the text of a path the document does not hold, and `resolve_with(src, root, given)` is
`resolve` with one:

```sysl
import sh.sysl.hocon.*
import sh.sysl.parsing.source_of
import sysl.env

main()
    val src = source_of("app.hocon", "port = 8080\nport = ${?PORT}\n")

    parse_with(src, name -> env.get(name)) match
        Ok(doc) -> println(render(doc.root))     // port = "9090", where PORT is 9090
        Err(d) -> println(d.render(src))
```

- **The document always wins**: the function is asked only for a path with no value there, and a value
  of `null` is a value.
- It is handed the path's names joined by dots, without quotes: `PORT`, or `a.b` for `${a.b}`.
- What it answers is a **string** value (`as_quoted`), `"9090"` and not 9090, at the substitution's
  span. It is text and nothing else: a `${` in it stays as it is.
- `None` is a path that names nothing: an error for `${PORT}`, and no setting at all for `${?PORT}`.

## Rows, for a caller in another language

`parse_rows(bytes, given)` answers a `Buf[Row]` instead of a tree: every value in the order written,
each followed by what it holds. A `Row { kind, key, key_line, key_column, line, column, text, count }`
holds only numbers and text, so a binding copies the list across in one piece and builds its own
tree, where a recursive `Value` would cross as a handle for each. A refusal is a `Refusal { line,
column, message, label, note }`. `given` is `parse_with`'s; one that answers `None` gives nothing.

## The lossless tree, and editing a file

`syntax(src)` reads a document into a tree that keeps every byte: `Syntax { src, root, pieces }`,
where `root` is a `Node` (`NBlock(entries, braced)`, `NList`, `NQuoted`, `NBare`, `NRef`, `NJoined`),
an `Entry { path: Buf[Key], span, value }` is one entry as written (`a.b = 1` is one entry with two
`Key`s), and `pieces` tile the text — blanks, new lines, comments, punctuation, keys, words, strings,
substitutions. `printed()` gives back the same bytes. **`parse` builds its values from this tree**
(`values_of(tree)`), so there is one reading of a file.

The edits rewrite the fewest bytes that have to change, and answer an `Edit { start, end, insert,
text }`: the bytes `start..<end` replaced by `insert`, and the whole new document. Each takes a key
path as a document writes one (`a.b."c.d"`) and a value as HOCON text.

- `replace_value(src, path, value)` rewrites only the value's bytes.
- `add_entry(src, path, value)` adds one line to the deepest block of the path that exists, after the
  sibling sharing most of its key, with the siblings' indent, separator and `=` column where they are
  lined up. A missing block is written nested, or as a dotted key where the file writes those. An
  inline block gains `, c = 3` in place, and is reflowed to a block, alone, past 100 columns.
- `remove_entry(src, path)` takes the entry's line, the comment lines directly above it with no blank
  line between, and a comment after it on its line; one sharing a line loses only itself and a comma.
- `set_value(src, path, value)` replaces where the path is set and adds where it is not.

An edit is refused, with the lines, where it would have to guess: a path written in two places
(`a.b = 1` and `a { b = 2 }`), a path that is only part of a longer dotted key, an entry under a
value that is not an object. Every result is read back before it is answered. Nothing is reordered
or reformatted.

```sysl
import sh.sysl.hocon.*
import sh.sysl.parsing.source_of

main()
    val text = "package {\n  name    = \"app\"  // the name\n  version = \"0.1.0\"\n}\n"

    add_entry(source_of("sysl.hocon", text), "package.sysl", "\"0.6.0\"") match
        Ok(e) -> println(e.text)      // the new line is `  sysl    = "0.6.0"`, and the comment stays
        Err(d) -> println(d.message)
```

## What is read

Objects with or without `=`/`:` before the brace, a root with or without braces (or an array),
dotted and quoted keys, `#` and `//` comments, separators by comma or new line, JSON's escapes
(surrogate pairs included), triple-quoted strings, unquoted strings and their concatenation,
substitutions `${a.b}` and `${?a.b}` (resolved against the root, forward references included),
concatenation of strings, objects (`${base} { pin = 16 }`) and arrays, merging of repeated objects,
CRLF line endings and a byte-order mark.

## Where a refusal points

At the first mistake, with a span. An object, array or string the input ends inside is reported
where the input ends — that is where the reader stopped and where the missing close belongs — with a
note naming where it was opened:

```
error: unclosed object — expected '}'
 --> sysl.hocon:3:1
  |
3 |
  | ^ the input ends here
  |
  = note: the '{' at line 1, column 9 is never closed
```

for `package {\n  name = "a"\n`.

A binding with nothing after it but the end of the input, inside braces, is that unclosed object
(`targets { default =` is a block the writer is still typing). The messages are the ones the sysl
compiler's manifest reader has always given, since that is this package's first reader.

## How deep a document may nest

128 levels unless the caller says otherwise, which is `default_max_depth`. `parse`, `parse_with`,
`parse_unresolved`, `parse_rows`, `syntax`, `resolve`, `resolve_with` and the four edits each take a
`max_depth` of their own, last:

```sysl
parse(src, max_depth = 512) match
    Ok(doc) -> println("read")
    Err(d) -> println(d.render(src))       // ... nested more than 512 deep
```

Reading, resolving and everything that walks a tree call themselves once per level, so a raised limit
spends stack, up to about 2 KB a level. An 8 MB main-thread stack (arm64 macOS, a default build)
overflows somewhere between 4,900 levels (objects or arrays written side by side) and 10,000 (a dotted
key), and a thread with 512 KB at a few hundred. Past that the program ends rather than answering, so
keep a limit for input you did not write well under it.

## What is refused, by name

- **`include`** — a document is read from one text this package was handed; it opens nothing.
- **`+=`** and **a value that refers to its own earlier setting** (`path = ${path}":/bin"`), which is
  reported as a substitution cycle. Both need the history of a key, which a tree does not keep.
- **A substitution that names nothing** in the document, unless it was written `${?path}` or the
  caller gave a value for it ([The environment](#the-environment)). `parse` itself never looks at an
  environment variable.
- **Text that is not UTF-8**, wherever it stands, at its first bad byte.
- **A document nested more than 128 deep**, or whatever the caller says
  ([How deep a document may nest](#how-deep-a-document-may-nest)): the root, each object, each array
  and each dot of a key is a level.
- **Substitutions that come to too much**: more than twice that limit deep (256 by default, 16 at
  least), counting each substitution followed on the way to a value, or more than 1,000,000 values or
  16 MiB of text in all. A few lines of `a1 = ${a0}${a0}` would otherwise ask for more memory than any
  machine has.
- **`/* … */`** — HOCON's comments are `#` and `//` to the end of the line; it has no block comment.
- `+` is allowed in an unquoted string except as the start of `+=`, so `1.0.0+build` needs no quotes.

## Licence

ISC — see `LICENSE`.
