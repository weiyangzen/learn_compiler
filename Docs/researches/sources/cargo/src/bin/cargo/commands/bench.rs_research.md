# Research: sources/cargo/src/bin/cargo/commands/bench.rs

## Purpose
This file implements `cargo bench` as a thin CLI-to-ops adapter. It defines benchmark-specific flags and converts them into `TestOptions` before delegating to Cargo’s benchmark runner.

## Important APIs/data structures
`cli()` defines benchmark target selection and pass-through args. `exec` builds `compile_options`, overrides `requested_profile` with the bench profile, and populates `cargo::ops::TestOptions`.

## Control flow
Execution loads the workspace, constructs compile options with `UserIntent::Bench`, sets the effective profile name, collects an optional benchmark name plus trailing benchmark args, and calls `ops::run_benches`.

## Dependencies
The file depends on `cargo::ops::{self, TestOptions}` and the shared `command_prelude` helpers for target, feature, job, and profile parsing. It relies on common compile-option creation instead of bespoke build logic.

## Integration points
It feeds directly into the generic test/bench execution machinery in `cargo::ops`. Because it reuses compile-option infrastructure, it integrates with profiles, target triples, unit graph emission, timing reports, and workspace package selection automatically.

## Risks
This command is small, so most risk is in argument translation: profile selection, no-run behavior, and bench argument forwarding. Any mismatch between clap target filters and `run_benches` expectations would surface as surprising benchmark selection.

## Test/build signals
There are no local tests; correctness is mostly signaled by successful compile-option construction and `ops::run_benches` integration. The explicit bench profile override is the main build-specific behavior in this file.
