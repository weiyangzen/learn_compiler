# Research: sources/cargo/tests/testsuite/multitarget.rs

## Purpose
This testsuite file checks Cargo behavior when multiple `--target` values are provided through CLI flags, configuration files, or environment variables.

## Important APIs/Data Structures
- `cross_compile::alternate()` and `rustc_host()`: provide distinct target triples.
- `cross_compile_disabled()` and `cross_compile_can_run_on_host()`: gate tests on environment capabilities.
- `project()` with `.cargo/config.toml` fixtures: models both CLI and config-driven target selection.
- `p.cargo(...)` plus assertions on generated binaries, docs, and stderr.

## Control Flow
Each `#[cargo_test]` builds a simple package, selects one or more targets, runs a Cargo subcommand, and asserts on the results. Positive cases cover `build`, `test`, `doc`, and `check` with two targets, duplicate targets, config values as string or list, and `CARGO_BUILD_TARGET`. Negative cases assert that `run` and `doc --open` reject multiple targets with a clear error.

## Dependencies
- `crate::prelude::*`
- `crate::utils::cross_compile::{...}`
- `cargo_test_support::{basic_manifest, cross_compile, project, rustc_host, str}`

## Integration Points
This file exercises Cargo's target-selection plumbing across CLI parsing, config deserialization, environment variables, cross-compilation helpers, and artifact layout under target-specific directories.

## Risks
The suite depends on cross-compilation availability and host-runner support, so many tests are conditionally skipped. Behavior differences between commands are intentional here, which means refactors to target-parsing logic can create subtle regressions.

## Test/Build Signals
Signals include existence of target-specific binaries and docs, expected `RUNNING` output for tests, and explicit error text for commands that only support a single target. The config string-vs-list test is especially useful for preventing deserialization regressions.
