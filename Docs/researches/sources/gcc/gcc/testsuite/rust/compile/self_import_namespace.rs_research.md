# Research: sources/gcc/gcc/testsuite/rust/compile/self_import_namespace.rs

## Purpose
This compile test uses `self_import_namespace.rs` to lock down visibility and privacy enforcement. The source comment highlights the intent directly: This only imports the module `foo`. The function `foo` lives in.

## Important APIs/data structures
- Callable items or macros defined here: foo, main.
- Crate or item attributes present in the file: feature, no_core.
- Feature gates enabled in this testcase: no_core.
- Module declarations used to shape visibility or path resolution: bar, foo.
- Imported paths that participate in the scenario: bar::foo::{self}.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.
- Inline `dg-error` or `dg-warning` annotations make diagnostic position and wording part of the expected control outcome.

## Dependencies
- Rust feature gates enabled here: no_core.
- Rust attributes shaping the compilation environment: feature, no_core.
- DejaGnu directives embedded in comments drive the harness contract: foo(); // { dg-error "expected value" }.
- Path dependencies visible in source: bar::foo::{self}.
- Local module names that the parser or resolver must connect: bar, foo.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- In-source modules and path references provide the local integration surface: modules bar, foo; imported paths bar::foo::{self}.
- Entry points or helper items exposed to the harness include foo, main.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Because expected failures are encoded inline, any change to message text, line mapping, or recovery order can flip the test result.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Expected diagnostic failures: dg-error: expected value.
