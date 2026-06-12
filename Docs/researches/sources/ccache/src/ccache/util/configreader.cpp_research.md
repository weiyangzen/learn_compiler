# Research: sources/ccache/src/ccache/util/configreader.cpp

## Purpose
Implements a configuration reader that supports indentation-based continuation lines and normalized value extraction.

## Important APIs/data structures
Implements `util::ConfigReader`, including internal helper `is_comment_or_blank`, constructor preprocessing, `read_next_raw_item`, and `read_next_item`. The key data structures are `Error`, `RawItem`, and `Item`.

## Control flow
Construction does two passes over the config text: first it identifies key lines, validates syntax, and records each key plus the byte offset where its value begins; then it computes the value span for each item by scanning forward to the next key and trimming trailing comments/blank lines. `read_next_raw_item()` returns the raw span metadata, while `read_next_item()` slices that raw span, strips whitespace, discards comment/blank continuation lines, and joins meaningful lines with spaces.

## Dependencies
Depends on string tokenization and whitespace helpers plus `tl::expected` for parse errors.

## Integration points
Any config parser that needs multi-line key/value support can build on this class instead of implementing ad hoc line continuation logic.

## Risks
The parser is indentation-sensitive and intentionally simple, so malformed spacing or missing `=` signs become hard errors. Value normalization joins lines with single spaces, which may lose significant formatting for consumers expecting verbatim multi-line content.

## Test/build signals
The two-pass design and line-numbered errors suggest this code is intended for user-facing config diagnostics, not just permissive internal parsing. It is small enough that targeted parser tests are likely appropriate.
