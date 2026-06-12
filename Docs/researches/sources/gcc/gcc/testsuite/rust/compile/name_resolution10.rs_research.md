# Research: sources/gcc/gcc/testsuite/rust/compile/name_resolution10.rs

## Purpose
This compile test uses `name_resolution10.rs` to lock down name resolution and scope lookup. The source comment highlights the intent directly: macros 2.0 get inserted in Ribs like items.

## Important APIs/data structures
- Callable items or macros defined here: main.
- Crate or item attributes present in the file: feature, no_core, macro_export.
- Feature gates enabled in this testcase: no_core, decl_macro.
- Module declarations used to shape visibility or path resolution: foo, bar, baz.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.

## Dependencies
- Rust feature gates enabled here: no_core, decl_macro.
- Rust attributes shaping the compilation environment: feature, no_core, macro_export.
- DejaGnu directives embedded in comments drive the harness contract: // { dg-options "-frust-compile-until=lowering" }.
- Local module names that the parser or resolver must connect: foo, bar, baz.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- In-source modules and path references provide the local integration surface: modules foo, bar, baz; imported paths none.
- Entry points or helper items exposed to the harness include main.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Compiler option signals: dg-options: -frust-compile-until=lowering.
- Success is signaled by the absence of unexpected diagnostics and by the file reaching the intended frontend or runtime phase.
