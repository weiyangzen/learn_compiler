# Research: sources/gcc/gcc/testsuite/rust/compile/prelude_import.rs

## Purpose
This compile test uses `prelude_import.rs` to lock down attribute gates and compiler configuration handling. The source comment highlights the intent directly: hehe.

## Important APIs/data structures
- Crate or item attributes present in the file: feature, no_core, prelude_import.
- Feature gates enabled in this testcase: no_core, prelude_import.
- Module declarations used to shape visibility or path resolution: core, prelude, v1.
- Imported paths that participate in the scenario: core::prelude::v1::*.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.

## Dependencies
- Rust feature gates enabled here: no_core, prelude_import.
- Rust attributes shaping the compilation environment: feature, no_core, prelude_import.
- Path dependencies visible in source: core::prelude::v1::*.
- Local module names that the parser or resolver must connect: core, prelude, v1.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- In-source modules and path references provide the local integration surface: modules core, prelude, v1; imported paths core::prelude::v1::*.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Success is signaled by the absence of unexpected diagnostics and by the file reaching the intended frontend or runtime phase.
