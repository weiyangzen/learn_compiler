# Research: sources/cargo/crates/rustfix/tests/everything/dedup-suggestions.fixed.rs

## Purpose
Golden output for a macro-expanded warning that can emit duplicate suggestions. It demonstrates the stabilized result after deduplicating identical edits.

## Important APIs/Data Structures
Inside the macro body, `std::mem::forget(&x);` becomes `let _ = &x;`. The repeated `foo!()` invocations are important because they cause the same macro-origin suggestion shape more than once.

## Control Flow
`main` invokes `foo!()` twice, but the file mainly serves as expected transformed source. The compile-time macro expansion is what matters for the test.

## Dependencies
Paired with its source and JSON fixtures, and reliant on `apply_suggestions` ignoring identical `AlreadyReplaced` conflicts.

## Integration Points
This case directly validates the deduplication logic in `lib.rs`: exact duplicate replacements from repeated macro diagnostics should not abort the entire fix pass.

## Risks
Macro backtraces and diagnostic spans are especially compiler-version-sensitive. If rustc changes whether duplicate suggestions are emitted, the reason this snapshot exists may become less obvious.

## Test/Build Signals
Used by the roundtrip harness to prove that duplicate macro-origin edits still converge to one valid source file that compiles.
