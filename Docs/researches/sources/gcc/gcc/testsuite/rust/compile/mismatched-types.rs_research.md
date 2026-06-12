# Research: sources/gcc/gcc/testsuite/rust/compile/mismatched-types.rs

## Purpose
This compile test uses `mismatched-types.rs` to lock down match pattern parsing and type checking. The source comment highlights the intent directly: ErrorCode::E0308.

## Important APIs/data structures
- Callable items or macros defined here: main, plus_one.
- Crate or item attributes present in the file: feature, no_core, allow.
- Feature gates enabled in this testcase: no_core.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.
- Inline `dg-error` or `dg-warning` annotations make diagnostic position and wording part of the expected control outcome.

## Dependencies
- Rust feature gates enabled here: no_core.
- Rust attributes shaping the compilation environment: feature, no_core, allow.
- DejaGnu directives embedded in comments drive the harness contract: plus_one("Not a number"); // { dg-error "mismatched types, expected .i32. but got .& str." }, let x: f32 = "Not a float"; // { dg-error "mismatched types, expected .f32. but got .& str." }.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- Entry points or helper items exposed to the harness include main, plus_one.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Because expected failures are encoded inline, any change to message text, line mapping, or recovery order can flip the test result.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Expected diagnostic failures: dg-error: mismatched types, expected .i32. but got .& str., dg-error: mismatched types, expected .f32. but got .& str..
