# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/fence-close-extra-after.rs

## Purpose
This fixture checks that a closing fence cannot carry trailing infostring-like content or other extra characters.

## Important APIs/Data Structures
- Opening fence `---`.
- Invalid closing line `---cargo`.
- Inline rustc expectation comment for the exact error.

## Control Flow
The parser opens a frontmatter block, then immediately encounters a malformed close. The expected behavior is a hard parse failure instead of silently accepting the line.

## Dependencies
- Driven by `script/rustc.rs` via the paired `.stderr` file.

## Integration Points
- Enforces strict syntax on frontmatter close delimiters, which Cargo depends on for unambiguous manifest slicing.

## Risks
- Relaxing close parsing could create ambiguous content boundaries and break existing manifest extraction guarantees.

## Test/Build Signals
- Failure fixture with expected status `101`.
- Diagnostic anchors on “extra characters after frontmatter close are not allowed”.
