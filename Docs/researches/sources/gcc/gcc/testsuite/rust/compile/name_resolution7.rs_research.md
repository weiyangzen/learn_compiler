# Research: sources/gcc/gcc/testsuite/rust/compile/name_resolution7.rs

## Purpose
This compile test uses `name_resolution7.rs` to lock down name resolution and scope lookup. The source comment highlights the intent directly: check that macros by example do not get inserted in ribs like regular items.

## Important APIs/data structures
- Callable items or macros defined here: foo.
- Crate or item attributes present in the file: feature, no_core.
- Feature gates enabled in this testcase: no_core.
- Module declarations used to shape visibility or path resolution: foo, bar, baz, qux.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.
- Inline `dg-error` or `dg-warning` annotations make diagnostic position and wording part of the expected control outcome.

## Dependencies
- Rust feature gates enabled here: no_core.
- Rust attributes shaping the compilation environment: feature, no_core.
- DejaGnu directives embedded in comments drive the harness contract: crate::foo::bar::baz::qux::foo!(); // { dg-error "could not resolve macro invocation" }, foo::bar::baz::qux::foo!(); // { dg-error "could not resolve macro invocation" }.
- Local module names that the parser or resolver must connect: foo, bar, baz, qux.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- In-source modules and path references provide the local integration surface: modules foo, bar, baz, qux; imported paths none.
- Entry points or helper items exposed to the harness include foo.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Because expected failures are encoded inline, any change to message text, line mapping, or recovery order can flip the test result.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Expected diagnostic failures: dg-error: could not resolve macro invocation.
