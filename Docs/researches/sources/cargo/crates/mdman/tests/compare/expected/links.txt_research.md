# Research: sources/cargo/crates/mdman/tests/compare/expected/links.txt

## Purpose
Captures the expected plain-text rendering of different link forms, including inline, reference, autolink, email, relative, included, and manual-page references.

## Important APIs/data structures
- Snapshot text only.
- Demonstrates resolved absolute URLs and retained unresolved reference syntax for unknown references.

## Control flow
- Loaded by `compare.rs` as the expected `.txt` output for the `links` fixture.
- Validates that relative links are joined against `https://example.org/` and that `other-cmd(1)`/`local-cmd(1)` display as manual references in text mode.

## Dependencies
- No executable dependencies in the file itself; semantically tied to `md_parser`, `TextFormatter`, and Handlebars include expansion.

## Integration points
- Verifies interaction between URL joining in `lib.rs`, template includes in `hbs.rs`, and link formatting in `format/text.rs`.

## Risks
- Unknown-reference handling reflects current parser behavior; future broken-link callbacks could change this expectation.
- Link wrapping and spacing are exact snapshot concerns.

## Test/build signals
- Used verbatim by snapshot tests to detect link-rendering regressions in text mode.
