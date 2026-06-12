# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/infostring-dot-nonleading.rs

## Purpose
This fixture separates rustc and Cargo semantics: rustc accepts an infostring containing a non-leading dot, while Cargo currently treats that infostring as unsupported.

## Important APIs/Data Structures
- Opening line `---Cargo.toml`.
- Comment `CARGO(fail): unsupported infostring`.

## Control Flow
The source parses as valid frontmatter syntax, but the Cargo-side manifest reader is expected to reject the specific infostring policy during `read-manifest`.

## Dependencies
- Routed through `script/rustc.rs`, which marks it as a failure fixture via its paired stderr file.

## Integration Points
- Important seam between rustc frontmatter syntax and Cargo’s narrower accepted manifest labels.

## Risks
- Confusing split ownership: syntax may still pass rustc checks while Cargo semantics fail later.

## Test/Build Signals
- Rust-side comment says `//@ check-pass`, but Cargo harness expects manifest-read failure.
