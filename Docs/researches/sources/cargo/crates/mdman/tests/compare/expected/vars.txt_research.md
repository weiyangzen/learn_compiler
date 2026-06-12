# Research: sources/cargo/crates/mdman/tests/compare/expected/vars.txt

## Purpose
Provides the expected plain-text output for the `vars` fixture, specifically validating template variable assignment and lowercase transformation behavior.

## Important APIs/data structures
- Tiny snapshot text only.
- Encodes output from the `set` decorator and `lower` helper.

## Control flow
- Used by `compare.rs` as the expected `.txt` output for the `vars` fixture.
- The file shows both the original and lowercased value, demonstrating that templating occurs before markdown rendering.

## Dependencies
- Behaviorally tied to `hbs.rs` custom decorator/helper and `TextFormatter`.

## Integration points
- Acts as focused regression coverage for template-context mutation rather than markdown formatting complexity.

## Risks
- Because the file is minimal, even small unrelated whitespace changes will break the snapshot.

## Test/build signals
- Snapshot oracle for variable/decorator handling in text output.
