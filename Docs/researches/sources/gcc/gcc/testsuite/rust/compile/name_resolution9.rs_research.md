# Research: sources/gcc/gcc/testsuite/rust/compile/name_resolution9.rs

## Purpose
This compile test uses a deliberately small Rust source file to exercise name resolution and scope lookup. It keeps the scenario narrow so gccrs and the DejaGnu harness can attribute success, failure, or emitted diagnostics to one frontend or runtime behavior.

## Important APIs/data structures
- Callable items or macros defined here: f.
- Crate or item attributes present in the file: feature, no_core.
- Feature gates enabled in this testcase: no_core.
- Module declarations used to shape visibility or path resolution: foo, bar.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.
- Inline `dg-error` or `dg-warning` annotations make diagnostic position and wording part of the expected control outcome.

## Dependencies
- Rust feature gates enabled here: no_core.
- Rust attributes shaping the compilation environment: feature, no_core.
- DejaGnu directives embedded in comments drive the harness contract: super::super::super::foo!(); // { dg-error "too many leading .super. keywords" }, // { dg-error "could not resolve macro invocation" "" { target *-*-* } .-1 }, super::crate::foo!(); // { dg-error ".crate. in paths can only be used" }, crate::foo::bar::super::foo!(); // { dg-error ".super. in paths can only be used" }.
- Local module names that the parser or resolver must connect: foo, bar.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- In-source modules and path references provide the local integration surface: modules foo, bar; imported paths none.
- Entry points or helper items exposed to the harness include f.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Because expected failures are encoded inline, any change to message text, line mapping, or recovery order can flip the test result.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Expected diagnostic failures: dg-error: too many leading .super. keywords, dg-error: could not resolve macro invocation" "" { target *-*-*, dg-error: .crate. in paths can only be used, dg-error: .super. in paths can only be used.
