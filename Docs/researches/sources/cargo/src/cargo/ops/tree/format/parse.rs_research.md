# Research: sources/cargo/src/cargo/ops/tree/format/parse.rs

## Purpose
This file is the tokenizer/parser for `cargo tree --format` strings. It does not interpret placeholders semantically; it only splits the input into raw text, placeholder names, or parse errors.

## Important APIs/Data Structures
- `RawChunk<'a>`: parser output enum with `Text`, `Argument`, and `Error`.
- `Parser<'a>`: stateful iterator over the source string.
- Helper methods: `consume`, `argument`, `name`, `text`.

## Control Flow
- `Parser::new` stores the original string and a peekable char-index iterator.
- `Iterator::next` examines the next character:
  1. `{` starts either an escaped literal `{{` or an argument placeholder.
  2. `}` starts either an escaped literal `}}` or an error.
  3. anything else extends a raw text segment until the next brace.
- `name` accepts alphabetic starts and then alphanumeric continuation; anything else yields an empty argument name.
- Unterminated placeholders consume the rest of the iterator and return `Error("expected '}'")`.

## Dependencies
- Pure standard-library implementation using `str::CharIndices` and `Peekable`.
- Semantic interpretation is deferred to `format/mod.rs`.

## Integration Points
- `Pattern::new` is the direct consumer.
- The parser’s choice to allow only alphabetic/alphanumeric placeholder names defines the syntactic contract for `--format`.

## Risks
- Empty placeholder names are syntactically possible and left for the caller to reject.
- The parser is intentionally minimal and does not support whitespace or complex placeholder syntax, so feature expansion must happen in the renderer instead.

## Test/Build Signals
- Natural test cases are escaped braces, unterminated placeholders, unexpected closing braces, and multi-chunk mixed text/argument strings.
- Because it is an iterator, sequencing behavior matters as much as individual token shapes.
