# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/fence-indented-mismatch.rs

## Purpose
This fixture targets a pathological recovery case where three dashes appear inside ordinary Rust code after an unclosed frontmatter start.

## Important APIs/Data Structures
- Opening `---cargo`.
- Function body containing `---x`.
- `//@ compile-flags: --crate-type lib` to avoid unrelated `main` diagnostics.

## Control Flow
The parser starts a frontmatter block and never sees a valid close at file start. Later, an indented `---x` in expression position should not be treated as a valid close, but recovery still emits an unclosed-frontmatter error plus a Rust lint about double negation.

## Dependencies
- Checked through `script/rustc.rs` and a `.stderr` expectation.

## Integration Points
- Exercises rustc recovery behavior that Cargo must tolerate when reporting embedded manifest errors.

## Risks
- Recovery heuristics are fragile; parser changes may shift which secondary diagnostics appear.

## Test/Build Signals
- Expected failure with unclosed-frontmatter diagnostics.
- Also validates preservation of downstream Rust warnings in malformed cases.
