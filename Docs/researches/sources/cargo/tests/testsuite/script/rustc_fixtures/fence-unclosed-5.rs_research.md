# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/fence-unclosed-5.rs

## Purpose
This fixture checks recovery from unclosed frontmatter when the next strong Rust syntax cue is a `use` item.

## Important APIs/Data Structures
- Opening `----cargo`.
- `use std::env;`.

## Control Flow
After failing to find a close fence, the parser emits the unclosed-frontmatter diagnostic and then resumes at the `use` statement, keeping the rest of the file parseable.

## Dependencies
- Exercised by the generated fixture harness.

## Integration Points
- Another regression case for user-facing diagnostics when embedded manifests are malformed near the top of a script.

## Risks
- Recovery anchor choice may drift, causing extra or missing diagnostics.

## Test/Build Signals
- Expected failure with frontmatter and experimental-feature errors.
