# Research: sources/cargo/crates/mdman/src/format/text.rs

## Purpose
Implements the wrapped plain-text output backend for `mdman`, including indentation rules, list formatting, heading layout, link rendering, and ASCII table generation.

## Important APIs/data structures
- `TextFormatter { url }`: formatter entrypoint.
- `TextRenderer`: mutable rendering state with `output`, current `indent`, `line`, `word`, parser, base `url`, and reusable `Table`.
- `Table`: collects alignments, rows, row buffer, and cell buffer for markdown table rendering.
- Helpers: `split_chunks`, `fill_row`, `fill_cell`.

## Control flow
- `TextFormatter::render` delegates to `TextRenderer::render`.
- `push_md` walks markdown events and:
  - manages paragraph spacing and indentation,
  - rewrites headings into uppercased or indented text blocks,
  - formats ordered/unordered lists by shifting indent,
  - disables wrapping inside code blocks,
  - delegates complete table parsing to `Table::process`,
  - handles CDATA-encoded option blocks emitted by the template layer.
- Word wrapping is line-buffered: text accumulates in `word`, flushes to `line`, then wraps at column 79.
- `Table::process` consumes nested table events, collects cell text, and `render`s a boxed ASCII table with simple proportional width shrinking.

## Dependencies
- Internal: `crate::EventIter`, `crate::util::{header_text, unwrap}`.
- External: `anyhow`, `pulldown-cmark`, `url`.
- Std: `fmt::Write`, `mem`.

## Integration points
- Selected by `mdman::convert` for `Format::Text`.
- The expected `.txt` outputs under `tests/compare/expected/*.txt` directly validate this file's behavior.
- Template options are encoded as ad hoc HTML tags and then interpreted here.

## Risks
- Several event kinds remain `unimplemented!` or unsupported, including math, task lists, footnotes, and HTML inside tables.
- Table layout is intentionally primitive and may produce suboptimal wrapping for long words or complex content.
- Non-space whitespace collapsing in `split_chunks` is simplistic; formatting fidelity depends on input shape.

## Test/build signals
- Strong snapshot coverage via `formatting.txt`, `links.txt`, `options.txt`, `tables.txt`, and `vars.txt`.
