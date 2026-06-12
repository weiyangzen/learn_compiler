# Research: sources/gcc/gcc/testsuite/rust/execute/torture/builtin_abort.rs

## Purpose
This execute torture test uses a deliberately small Rust source file to exercise visibility and privacy enforcement. It keeps the scenario narrow so gccrs and the DejaGnu harness can attribute success, failure, or emitted diagnostics to one frontend or runtime behavior.

## Important APIs/data structures
- Callable items or macros defined here: abort, main.
- Crate or item attributes present in the file: feature, no_core.
- Feature gates enabled in this testcase: no_core, rustc_attrs, intrinsics.
- Module declarations used to shape visibility or path resolution: intrinsics.
- Foreign-interface surface touched by the file: extern ABIs rust-intrinsic.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For execute tests, runtime control reaches observable results through the return value from `main` or equivalent helper calls.

## Dependencies
- Rust feature gates enabled here: no_core, rustc_attrs, intrinsics.
- Rust attributes shaping the compilation environment: feature, no_core.
- DejaGnu directives embedded in comments drive the harness contract: // { dg-shouldfail "abort should stop the program" }.
- Local module names that the parser or resolver must connect: intrinsics.

## Integration points
- The file integrates into the GCC Rust testsuite as a `execute torture test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Execute cases integrate frontend correctness with runtime behavior by compiling a tiny program and comparing stdout or process status against `dg-output` expectations.
- In-source modules and path references provide the local integration surface: modules intrinsics; imported paths none.
- Entry points or helper items exposed to the harness include abort, main.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.
- Runtime-oriented tests can hide platform sensitivity in ABI details, stdout formatting, or inline assembly constraints.

## Test/build signals
- Harness mode is effectively `execute` even when the file omits an explicit `dg-do` line.
- Success is signaled by the absence of unexpected diagnostics and by the file reaching the intended frontend or runtime phase.
