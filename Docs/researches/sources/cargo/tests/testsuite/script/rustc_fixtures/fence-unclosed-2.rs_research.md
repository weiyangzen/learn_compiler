# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/fence-unclosed-2.rs

## Purpose
This fixture demonstrates a less recoverable unclosed-frontmatter case where leading whitespace on the feature attribute blocks the normal recovery strategy.

## Important APIs/Data Structures
- Opening `----cargo`.
- Indented `#![feature(frontmatter)]`.
- String literal containing `"----"`.

## Control Flow
Because the feature line is indented, the parser should keep treating the file as inside frontmatter and emit both “unclosed frontmatter” and feature-gate related diagnostics.

## Dependencies
- Consumed by `script/rustc.rs`.
- Uses `--crate-type lib` to constrain unrelated errors.

## Integration Points
- Captures how malformed formatting affects parser recovery, which matters for user-facing embedded manifest errors.

## Risks
- Highly recovery-sensitive; parser changes may alter whether the rest of the file is consumed as manifest content or Rust source.

## Test/Build Signals
- Expected failure with multiple diagnostics recorded in the paired stderr fixture.
