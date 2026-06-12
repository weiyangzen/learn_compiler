# Research: sources/cargo/crates/mdman/tests/compare/expected/options.txt

## Purpose
Defines the expected plain-text rendering for command synopsis, nested option groups, multiple aliases, named arguments, and example blocks in the `options` fixture.

## Important APIs/data structures
- Snapshot text only.
- Encodes formatter expectations for option-term grouping and description indentation.

## Control flow
- Consumed by `compare.rs` as the `.txt` oracle for `Format::Text` on the `options` fixture.
- Exercises the full Handlebars options pipeline: `{{#options}}`, `{{#option}}`, and final text rendering of the generated pseudo-HTML description list.

## Dependencies
- No code dependencies in-file; behaviorally tied to `hbs.rs` plus `format/text.rs`.

## Integration points
- Validates that options blocks render to stable text with grouped aliases and preserved list structure inside option descriptions.
- Also covers manual references in the "SEE ALSO" section.

## Risks
- Highly sensitive to whitespace and wrapping changes.
- Because options are rendered through helper-generated HTML markers, breakage can come from either templating or formatting layers.

## Test/build signals
- Snapshot comparison makes this a key regression target for option formatting.
