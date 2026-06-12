# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/infostring-space.rs

## Purpose
This fixture rejects infostrings containing spaces, enforcing the single-identifier rule.

## Important APIs/Data Structures
- Opening line `--- cargo clippy`.

## Control Flow
The parser tokenizes the infostring and fails once it sees multiple space-separated identifiers.

## Dependencies
- Run by the rustc fixture harness.

## Integration Points
- Prevents ambiguous or multi-tool frontmatter labels from being accepted accidentally.

## Risks
- Any change toward multi-word infostrings would require policy decisions across rustc and Cargo.

## Test/Build Signals
- Expected invalid-infostring failure.
