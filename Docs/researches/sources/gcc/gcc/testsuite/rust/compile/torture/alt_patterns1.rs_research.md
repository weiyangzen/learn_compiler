# Research: sources/gcc/gcc/testsuite/rust/compile/torture/alt_patterns1.rs

## Purpose
This compile torture test uses a deliberately small Rust source file to exercise attribute gates and compiler configuration handling. It keeps the scenario narrow so gccrs and the DejaGnu harness can attribute success, failure, or emitted diagnostics to one frontend or runtime behavior.

## Important APIs/data structures
- Declared Rust types or traits: E.
- Callable items or macros defined here: foo, bar, baz_correct, baz_wrong.
- Crate or item attributes present in the file: feature, no_core.
- Feature gates enabled in this testcase: no_core.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.
- Inline `dg-error` or `dg-warning` annotations make diagnostic position and wording part of the expected control outcome.

## Dependencies
- Rust feature gates enabled here: no_core.
- Rust attributes shaping the compilation environment: feature, no_core.
- DejaGnu directives embedded in comments drive the harness contract: // { dg-error "variable .a. is bound inconsistently across pattern alternatives .E0409." "" { target *-*-* } .-1 }, // { dg-error "variable .b. is not bound in all patterns .E0408." "" { target *-*-* } .-1 }, // { dg-error "variable .z. is not bound in all patterns .E0408." "" { target *-*-* } .-1 }.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile torture test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- Entry points or helper items exposed to the harness include foo, bar, baz_correct, baz_wrong.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Because expected failures are encoded inline, any change to message text, line mapping, or recovery order can flip the test result.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Expected diagnostic failures: dg-error: variable .a. is bound inconsistently across pattern alternatives .E0409." "" { target *-*-*, dg-error: variable .b. is not bound in all patterns .E0408." "" { target *-*-*, dg-error: variable .z. is not bound in all patterns .E0408." "" { target *-*-*.
