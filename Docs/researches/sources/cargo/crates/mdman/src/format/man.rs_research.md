# Research: sources/cargo/crates/mdman/src/format/man.rs

## Purpose
Implements the roff/man formatter for `mdman`, translating parsed markdown events into troff directives and escaped text suitable for man-page generation.

## Important APIs/data structures
- `ManFormatter { url }`: formatter entrypoint implementing `Formatter`.
- `ManRenderer`: stateful event consumer with `output`, markdown `parser`, and `font_stack`.
- `Font` enum and `Font::str_from_stack` emulate nested bold/italic transitions.
- Helper `escape` maps Unicode and troff-sensitive characters into safe man-page sequences.

## Control flow
- `ManFormatter::render` delegates to `ManRenderer::render`, which creates a parser through `crate::md_parser`.
- `push_man` drives the event loop:
  - headings become `.TH`, `.SH`, or `.SS`.
  - paragraphs, block quotes, code blocks, lists, and tables emit troff structural directives.
  - inline emphasis/code/link events push/pop font state and append URLs on link close.
  - CDATA-wrapped HTML emitted by option helpers is treated specially to inject pre-rendered option blocks.
- `push_top_header` consumes the first H1, parses `name(section)`, enables the `tbl` preprocessor, and writes the top-level `.TH` header.

## Dependencies
- Internal: `crate::EventIter`, `crate::util::{header_text, parse_name_and_section}`.
- External: `anyhow`, `pulldown-cmark`, `url`.
- Uses `std::fmt::Write` for incremental emission.

## Integration points
- Selected by `mdman::convert` when `Format::Man` is requested.
- Cooperates with `hbs.rs` option helpers via CDATA markers and with `md_parser` for relative-URL expansion.
- Output is exercised by snapshot tests under `tests/compare`.

## Risks
- Several markdown event kinds are `unimplemented!` or ignored: footnotes, task lists, inline/display math, inline HTML, and images.
- `escape` rejects unsupported characters with a hard error, making the formatter intentionally conservative.
- Link handling stores only the last seen link metadata and assumes balanced parser events.

## Test/build signals
- Covered indirectly by `tests/compare` golden files for formatting, links, options, tables, and vars.
- Invalid-input tests also exercise templating paths that feed this formatter.
