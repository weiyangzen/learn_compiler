# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/infostring-comma.rs

## Purpose
This fixture ensures frontmatter infostrings are restricted to a single identifier and cannot contain commas.

## Important APIs/Data Structures
- Opening line `---cargo,clippy`.

## Control Flow
The parser inspects the infostring on the opening fence and rejects it before any manifest content is considered.

## Dependencies
- Driven by `script/rustc.rs` with a `.stderr` assertion.

## Integration Points
- Locks down the syntax contract for Cargo-recognized frontmatter labels.

## Risks
- Any future broadening of infostring syntax would require deliberate fixture updates.

## Test/Build Signals
- Expected failure: “invalid infostring for frontmatter”.
