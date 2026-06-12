# Research: sources/cargo/crates/mdman/tests/compare/expected/tables.txt

## Purpose
Stores the expected plain-text table rendering for the `tables` fixture, covering single-column tables, multi-column wrapping, alignment, and link text inside cells.

## Important APIs/data structures
- Snapshot text only.
- Reflects the boxed-ASCII table layout emitted by `TextFormatter`'s `Table` helper.

## Control flow
- Loaded by `compare.rs` for the `tables` fixture when text output is requested.
- The multiple examples in the file correspond to different alignment and wrapping scenarios the table renderer must support.

## Dependencies
- Conceptually depends on `format/text.rs` table parsing and `fill_cell`/`fill_row` width logic.

## Integration points
- Validates the formatter's internal table width calculation, wrapping, and relative-link text handling.

## Risks
- Small algorithmic changes to width shrinking or wrapping will rewrite many lines in this file.
- The renderer is intentionally primitive, so this file also documents current limitations.

## Test/build signals
- Snapshot failures here usually indicate text-table layout regressions.
