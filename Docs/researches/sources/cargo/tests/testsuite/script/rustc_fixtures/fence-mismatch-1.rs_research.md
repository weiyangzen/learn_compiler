# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/fence-mismatch-1.rs

## Purpose
This fixture checks that opening and closing fence lengths must match exactly.

## Important APIs/Data Structures
- Opening `---cargo`.
- Closing `----`.

## Control Flow
The parser records the opening fence width, then rejects the different-width close with a targeted mismatch diagnostic.

## Dependencies
- Read by the `script/rustc.rs` harness with a `.stderr` assertion.

## Integration Points
- Protects Cargo’s embedded-manifest delimiter matching logic.

## Risks
- If Cargo/rustc normalize all dash runs indiscriminately, mismatched delimiters could be accepted and split manifests incorrectly.

## Test/Build Signals
- Failure expected with “frontmatter close does not match the opening”.
