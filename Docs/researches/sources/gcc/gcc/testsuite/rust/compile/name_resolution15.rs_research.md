# Research: sources/gcc/gcc/testsuite/rust/compile/name_resolution15.rs

## Purpose
This compile test uses a deliberately small Rust source file to exercise name resolution and scope lookup. It keeps the scenario narrow so gccrs and the DejaGnu harness can attribute success, failure, or emitted diagnostics to one frontend or runtime behavior.

## Important APIs/data structures
- Declared Rust types or traits: Foo.
- Callable items or macros defined here: Foo, main.
- Crate or item attributes present in the file: feature, no_core.
- Feature gates enabled in this testcase: no_core, decl_macro.
- Module declarations used to shape visibility or path resolution: foo.
- Imported paths that participate in the scenario: self::Foo as Fo.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.

## Dependencies
- Rust feature gates enabled here: no_core, decl_macro.
- Rust attributes shaping the compilation environment: feature, no_core.
- Path dependencies visible in source: self::Foo as Fo.
- Local module names that the parser or resolver must connect: foo.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- In-source modules and path references provide the local integration surface: modules foo; imported paths self::Foo as Fo.
- Entry points or helper items exposed to the harness include Foo, main.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Success is signaled by the absence of unexpected diagnostics and by the file reaching the intended frontend or runtime phase.
