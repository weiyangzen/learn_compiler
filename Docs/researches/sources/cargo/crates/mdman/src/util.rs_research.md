# Research: sources/cargo/crates/mdman/src/util.rs

## Purpose
Holds small parser utilities shared across `mdman` formatters and section extraction logic.

## Important APIs/data structures
- `parse_name_and_section(text) -> Result<(&str, u8), Error>`
- `header_text(parser) -> Result<CowStr, Error>`
- `unwrap(text, front, back) -> &str`

## Control flow
- `parse_name_and_section` splits on `(` and `)`, requires exactly two components, and parses the section number as `u8`.
- `header_text` consumes the next two markdown events and requires them to be `Text` followed by `End(Heading)`.
- `unwrap` trims whitespace, then strips the requested leading and trailing markers.

## Dependencies
- Internal: `crate::EventIter`.
- External: `anyhow`, `pulldown-cmark`.

## Integration points
- `parse_name_and_section` is used by `lib.rs` and `format/man.rs`.
- `header_text` is central to both the man and text formatters' heading handling.
- `unwrap` is used by markdown and text option rendering.

## Risks
- `header_text` only accepts plain text headings; emphasized or otherwise structured headings error out.
- `parse_name_and_section` is strict and rejects extra parentheses or nonnumeric sections.

## Test/build signals
- No local tests.
- Behavior is indirectly validated by all successful conversions that rely on H1 headings and option HTML stripping.
