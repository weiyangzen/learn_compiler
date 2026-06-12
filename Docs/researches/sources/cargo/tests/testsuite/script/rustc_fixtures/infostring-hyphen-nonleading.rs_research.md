# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/infostring-hyphen-nonleading.rs

## Purpose
This fixture shows that non-leading hyphens are syntactically acceptable in an infostring, even though Cargo may still reject the specific label semantically.

## Important APIs/Data Structures
- Opening line `--- Cargo-toml`.
- Comment `CARGO(fail): unsupported infostring`.

## Control Flow
Rust frontmatter syntax accepts the infostring form, but Cargo’s manifest reader is expected to fail on unsupported infostring semantics.

## Dependencies
- Executed through `script/rustc.rs`.

## Integration Points
- Mirrors the dotted infostring case and documents the split between parser acceptance and Cargo policy.

## Risks
- Future Cargo support expansion for alternative infostrings would change this expected outcome.

## Test/Build Signals
- Rust comment is `//@ check-pass`; Cargo harness expects failure via stderr snapshot.
