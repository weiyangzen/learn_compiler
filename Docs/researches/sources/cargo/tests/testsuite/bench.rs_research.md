# Research: sources/cargo/tests/testsuite/bench.rs

## Purpose

This file is Cargo's integration suite for `cargo bench`. It checks target selection, benchmark discovery, workspace/package scoping, command-line passthrough, no-run behavior, JSON output, verbose output, and several edge cases around benches interacting with bins, libs, examples, and workspaces.

## Important APIs and Data Structures

- `#[cargo_test(nightly, reason = "bench")]` marks most benchmark-execution tests as nightly-only because they rely on unstable Rust benchmark support.
- `project()` builds synthetic packages with combinations of `src/main.rs`, `src/lib.rs`, `benches/*.rs`, `tests/*.rs`, examples, or workspace members.
- Manifest helpers such as `basic_bin_manifest`, `basic_lib_manifest`, and `basic_manifest` reduce boilerplate for common fixtures.
- `p.cargo(...)` drives the CLI and validates outcomes with `.with_stdout_data(...)`, `.with_stderr_data(...)`, `.with_status(...)`, and `.run()`.
- `p.process(&p.bin(...))` is used in early tests to prove the normal binary still runs independently of benchmark mode.
- Output matchers in `str!` encode expected compilation lines, benchmark runner output, JSON messages, and environment-printing behavior.

## Control Flow

The file is organized around benchmark command behavior rather than one shared helper:

1. Early tests validate the basic `cargo bench` path on a single binary and then narrow target selection with `--benches`, `--bins`, and `--bench <name>`.
2. Several tests check target enumeration and naming conflicts, including multiple benches, similar lib/bin/bench names, and cases where only a subset of targets should run.
3. Failure-path coverage includes a benchmark that panics, verifying that Cargo reports benchmark failure and preserves rerun hints.
4. Middle sections test integration with different crate topologies: library-plus-binary packages, deep path dependencies, explicitly declared benches, implicitly discovered benches, autodiscovery behavior in edition 2015, and cases where examples should not be benchmarked by default.
5. Command-surface tests validate CLI passthrough after `--`, running benches twice, interaction with prior `cargo build`, and packages with overlapping lib/bin names.
6. Later sections focus on flags and output modes: `--no-run`, `--message-format=json`, `--no-fail-fast`, multi-package/workspace selection, `--workspace`, `--all`, exclusion globs, virtual-manifest behavior, and legacy bench-name compatibility.
7. The tail verifies JSON artifact metadata includes benchmark executables and that verbose mode prints the environment/runner details Cargo passes through to benchmark processes.

## Dependencies

- `crate::prelude::*` for the Cargo test harness.
- `cargo_test_support::{basic_bin_manifest, basic_lib_manifest, basic_manifest, project, str}` for fixture setup and output assertions.
- Nightly Rust benchmark support via `#![feature(test)]`, `extern crate test`, and `#[bench]`.
- Cargo subcommands including `bench`, `build`, `check`, and workspace-selection flags.

## Integration Points

- Cargo target graph resolution: the suite verifies which bins, libs, benches, tests, and examples are selected under each `cargo bench` flag combination.
- Rust benchmark harness integration: many tests assert the stdout shape emitted by libtest benchmark execution.
- Workspace/package selection: multi-package and virtual-manifest tests ensure `cargo bench` respects workspace roots, member filtering, and exclude globs.
- Output contracts: verbose stderr, JSON message output, and `--no-run` behavior are all validated as stable integration surfaces for tools and users.
- Artifact metadata: the JSON artifact test checks that benchmark executables are surfaced to downstream consumers.

## Risks

- These tests depend heavily on exact runner output from nightly benchmark infrastructure, so upstream changes in libtest formatting or unstable benchmark behavior can trigger churn.
- Timing placeholders reduce brittleness, but benchmark stdout/stderr sequencing is still sensitive to Cargo and rustc output changes.
- Workspace-selection coverage is broad, which is useful but makes this file a likely failure hotspot for unrelated package-selection refactors.
- Because many fixtures combine multiple target kinds, regressions can be difficult to attribute to discovery, selection, execution, or output-formatting logic without deeper triage.
- Nightly gating means some behavior is intentionally untested on stable paths, leaving a split validation surface.

## Test/Build Signals

- Successful benchmark runs emit `[COMPILING]`, `[FINISHED]`, and one or more `[RUNNING]` lines followed by libtest benchmark output such as `bench: ... ns/iter`.
- Failure cases return status `101` and include command-specific rerun hints like ``to rerun pass `--bin foo``` when a benchmark panics.
- `--no-run` tests signal that Cargo can finish compilation and message emission without launching benchmark binaries.
- Workspace and package-selection tests signal correctness by which benchmark binaries appear in stderr, not just by exit code.
- JSON-oriented tests are especially important build signals for tooling because they validate the machine-readable contract around benchmark artifacts and build completion.
