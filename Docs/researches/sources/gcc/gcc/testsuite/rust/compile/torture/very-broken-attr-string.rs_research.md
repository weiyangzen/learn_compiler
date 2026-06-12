# Research: sources/gcc/gcc/testsuite/rust/compile/torture/very-broken-attr-string.rs

## Purpose
This compile torture test uses a deliberately small Rust source file to exercise lexing and tokenization edge cases. It keeps the scenario narrow so gccrs and the DejaGnu harness can attribute success, failure, or emitted diagnostics to one frontend or runtime behavior.

## Important APIs/data structures
- The file relies more on syntactic form and inline directives than on a large explicit API surface.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.
- Inline `dg-error` or `dg-warning` annotations make diagnostic position and wording part of the expected control outcome.

## Dependencies
- DejaGnu directives embedded in comments drive the harness contract: // { dg-excess-errors "...." }, // { dg-error "unended string literal" "" { target *-*-* } .+1 }.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile torture test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Because expected failures are encoded inline, any change to message text, line mapping, or recovery order can flip the test result.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Expected diagnostic failures: dg-error: unended string literal" "" { target *-*-*.
