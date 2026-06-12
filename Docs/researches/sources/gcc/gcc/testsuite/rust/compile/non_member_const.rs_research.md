# Research: sources/gcc/gcc/testsuite/rust/compile/non_member_const.rs

## Purpose
This compile test uses `non_member_const.rs` to lock down match pattern parsing and type checking. The source comment highlights the intent directly: https://doc.rust-lang.org/error_codes/E0323.html.

## Important APIs/data structures
- Declared Rust types or traits: Foo, N, Bar.
- Callable items or macros defined here: main.
- Crate or item attributes present in the file: feature, no_core, allow.
- Feature gates enabled in this testcase: no_core.
- `impl` blocks target these types or traits: Foo for Bar.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- A `match` expression drives the core scenario, so pattern validation, arm typing, and exhaustiveness-related logic are central to the testcase.
- Loop constructs in the body force gccrs to validate label handling, break/continue edges, and block expression typing.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.
- Inline `dg-error` or `dg-warning` annotations make diagnostic position and wording part of the expected control outcome.

## Dependencies
- Rust feature gates enabled here: no_core.
- Rust attributes shaping the compilation environment: feature, no_core, allow.
- DejaGnu directives embedded in comments drive the harness contract: impl Foo for Bar {// { dg-error "missing N in implementation of trait .Foo." }, const N : u32 = 0; // { dg-error "item .N. is an associated const, which does not match its trait .Foo." }.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- Entry points or helper items exposed to the harness include main.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Because expected failures are encoded inline, any change to message text, line mapping, or recovery order can flip the test result.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Expected diagnostic failures: dg-error: missing N in implementation of trait .Foo., dg-error: item .N. is an associated const, which does not match its trait .Foo..
