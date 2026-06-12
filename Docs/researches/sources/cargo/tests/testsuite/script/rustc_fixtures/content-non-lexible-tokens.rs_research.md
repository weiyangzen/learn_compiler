# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/content-non-lexible-tokens.rs

## Purpose
This fixture proves that frontmatter bodies may contain characters that Rust’s normal lexer would reject, because the block is consumed as frontmatter content rather than Rust source.

## Important APIs/Data Structures
- Frontmatter description containing emoji and variation-selector content.
- `#![feature(frontmatter)]`.

## Control Flow
The file presents a frontmatter block followed by a trivial `main`. The test harness reads the embedded manifest and expects success, confirming the non-lexable characters are accepted inside the frontmatter channel.

## Dependencies
- Exercised by `script/rustc.rs`.
- Depends on rustc’s frontmatter feature gate and Cargo’s manifest-reading path.

## Integration Points
- Guards the lexical boundary between Rust tokens and Cargo metadata text.
- Ensures Cargo does not accidentally route frontmatter text through the standard Rust lexer.

## Risks
- Unicode normalization or parser refactors could turn a formerly accepted content path into a lexical failure.

## Test/Build Signals
- Declared `//@ check-pass`.
- Paired `.stdout` manifest expectation confirms successful read-manifest behavior.
