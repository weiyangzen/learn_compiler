# Research: sources/gcc/gcc/testsuite/rust/compile/privacy2.rs

## Purpose
This compile test uses a deliberately small Rust source file to exercise visibility and privacy enforcement. It keeps the scenario narrow so gccrs and the DejaGnu harness can attribute success, failure, or emitted diagnostics to one frontend or runtime behavior.

## Important APIs/data structures
- Callable items or macros defined here: tangerine, berry.
- Crate or item attributes present in the file: feature, no_core.
- Feature gates enabled in this testcase: no_core.
- Module declarations used to shape visibility or path resolution: orange, green, blue.
- Imported paths that participate in the scenario: super::super::tangerine.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.

## Dependencies
- Rust feature gates enabled here: no_core.
- Rust attributes shaping the compilation environment: feature, no_core.
- DejaGnu directives embedded in comments drive the harness contract: // { dg-additional-options "-w" }.
- Path dependencies visible in source: super::super::tangerine.
- Local module names that the parser or resolver must connect: orange, green, blue.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- In-source modules and path references provide the local integration surface: modules orange, green, blue; imported paths super::super::tangerine.
- Entry points or helper items exposed to the harness include tangerine, berry.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Compiler option signals: dg-additional-options: -w.
- Success is signaled by the absence of unexpected diagnostics and by the file reaching the intended frontend or runtime phase.
