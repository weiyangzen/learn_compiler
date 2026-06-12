# Research: sources/cargo/crates/rustfix/tests/everything/dedup-suggestions.rs

## Purpose
Live source fixture for a warning produced inside a macro body, designed to trigger duplicate suggestions when the macro is invoked more than once. It checks that rustfix handles repeated identical replacements gracefully.

## Important APIs/Data Structures
Defines macro `foo!` that expands to `std::mem::forget(&x);`, then invokes it twice in `main`. The macro indirection is the key structure because the warning originates in expanded code.

## Control Flow
The test harness compiles this file, parses warning JSON, applies suggestions in reverse order, and expects the deduplicated result in the fixed snapshot.

## Dependencies
Associated with `dedup-suggestions.json` and `dedup-suggestions.fixed.rs`.

## Integration Points
Exercises a realistic interaction between lint diagnostics, macro expansion metadata, and the duplicate-edit handling in `apply_suggestions`.

## Risks
Macro-origin diagnostics can vary across compiler versions or flags, potentially changing span provenance or applicability. Because the warning is not an error, future compiler behavior might also alter whether the fix is emitted under the same settings.

## Test/Build Signals
End-to-end success requires rustc to emit the lint, rustfix to avoid fatal duplicate-conflict errors, and the fixed output to match and compile.
