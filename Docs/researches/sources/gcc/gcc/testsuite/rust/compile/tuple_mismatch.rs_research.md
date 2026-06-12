# Research: sources/gcc/gcc/testsuite/rust/compile/tuple_mismatch.rs

## Purpose
This compile test uses `tuple_mismatch.rs` to lock down match pattern parsing and type checking. The source comment highlights the intent directly: The lhs and rhs sizes don't match, but we still resolve 'a' to be bool, we don't.

## Important APIs/data structures
- Callable items or macros defined here: main, foo.
- Crate or item attributes present in the file: feature, no_core.
- Feature gates enabled in this testcase: no_core.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- A `match` expression drives the core scenario, so pattern validation, arm typing, and exhaustiveness-related logic are central to the testcase.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.
- Inline `dg-error` or `dg-warning` annotations make diagnostic position and wording part of the expected control outcome.

## Dependencies
- Rust feature gates enabled here: no_core.
- Rust attributes shaping the compilation environment: feature, no_core.
- DejaGnu directives embedded in comments drive the harness contract: let (_,) = 1; // { dg-error "expected <integer>, found tuple" }, let (_,) = (1, 2); // { dg-error "expected a tuple with 2 elements, found one with 1 element" }, let (_, _) = (1, 2, 3); // { dg-error "expected a tuple with 3 elements, found one with 2 elements" }, let (_, _) = (1,); // { dg-error "expected a tuple with 1 element, found one with 2 elements" }, let (_, .., _) = (1,); // { dg-error "expected a tuple with 1 element, found one with 2 elements" }, fn foo() -> i32 { // { dg-error "mismatched types, expected .i32. but got .bool." }, and 1 more.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- Entry points or helper items exposed to the harness include main, foo.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Because expected failures are encoded inline, any change to message text, line mapping, or recovery order can flip the test result.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Expected diagnostic failures: dg-error: expected <integer>, found tuple, dg-error: expected a tuple with 2 elements, found one with 1 element, dg-error: expected a tuple with 3 elements, found one with 2 elements, dg-error: expected a tuple with 1 element, found one with 2 elements, dg-error: mismatched types, expected .i32. but got .bool..
