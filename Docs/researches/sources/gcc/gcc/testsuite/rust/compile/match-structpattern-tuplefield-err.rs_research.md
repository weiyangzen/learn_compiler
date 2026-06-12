# Research: sources/gcc/gcc/testsuite/rust/compile/match-structpattern-tuplefield-err.rs

## Purpose
This compile test uses a deliberately small Rust source file to exercise match pattern parsing and type checking. It keeps the scenario narrow so gccrs and the DejaGnu harness can attribute success, failure, or emitted diagnostics to one frontend or runtime behavior.

## Important APIs/data structures
- Declared Rust types or traits: TupStruct.
- Callable items or macros defined here: main.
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
- DejaGnu directives embedded in comments drive the harness contract: // { dg-error "variant TupStruct does not have a field named 2 .E0026." "" { target *-*-* } .-1 }, // { dg-error "pattern does not mention fields 0, 1 .E0027." "" { target *-*-* } .-1 }, // { dg-error "variant TupStruct does not have a field named 3 .E0026." "" { target *-*-* } .-2 }, // { dg-error "tuple variant .TupStruct. written as struct variant .E0769." "" { target *-*-* } .-1 }, // { dg-error "mismatched types, expected .i32. but got .f32. .E0308." "" { target *-*-* } .-1 }.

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
- Expected diagnostic failures: dg-error: variant TupStruct does not have a field named 2 .E0026." "" { target *-*-*, dg-error: pattern does not mention fields 0, 1 .E0027." "" { target *-*-*, dg-error: variant TupStruct does not have a field named 3 .E0026." "" { target *-*-*, dg-error: tuple variant .TupStruct. written as struct variant .E0769." "" { target *-*-*, dg-error: mismatched types, expected .i32. but got .f32. .E0308." "" { target *-*-*.
