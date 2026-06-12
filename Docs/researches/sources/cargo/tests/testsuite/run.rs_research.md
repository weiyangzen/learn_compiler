# Research: sources/cargo/tests/testsuite/run.rs

## Purpose
This file is the broad regression suite for `cargo run`. It checks target selection, CLI/config flag handling, argument forwarding, workspace behavior, `default-run`, example autodiscovery, profile selection, runtime environment setup, and platform-specific executable lookup behavior. The file acts as an end-to-end contract for how Cargo chooses one runnable artifact and how it invokes that artifact after build.

## Important APIs/data structures
- `project()` / `Project`: the test harness builder used to create ad hoc package layouts, workspaces, config files, and source trees.
- `p.cargo(...)`: constructs a command runner bound to the generated project and is the main API under test.
- `str![[...]]`: snapshot-like matcher for stderr/stdout expectations, often masking roots, hashes, and elapsed times.
- `basic_manifest`, `basic_bin_manifest`, `basic_lib_manifest`: manifest helpers used in smaller scenarios.
- `autodiscover_examples_project(rust_edition, autoexamples) -> Project`: local helper that centralizes example-autodiscovery setups across edition/config combinations.
- `dylib_path_envvar()`: platform-aware helper used by the library path propagation tests to inspect the dynamic library search environment.

## Control flow
- Most tests follow the same pattern: create a project, invoke `cargo run` with a specific flag or workspace state, then assert exact stderr/stdout and status.
- Early tests focus on front-end option handling: `--quiet`, `--verbose`, invalid `--silent`, and config precedence between CLI flags and `.cargo/config.toml`.
- The next cluster validates target inference: single bin defaults, missing main files, too many bins, `--bin`, `--example`, `default-run`, and error/help output when names are ambiguous or missing.
- `autodiscover_examples_project` drives a dedicated block covering Rust 2015 vs 2018 behavior and `autoexamples = true/false`, showing how inferred example targets changed across editions.
- Workspace-heavy tests cover ambiguous target names, default-members filtering, package selection, and the error formatting for virtual workspaces and glob-like inputs.
- Later tests move from selection to execution semantics: forwarding positional args and literal `--`, running release builds, invoking from the executable directory, and preserving environment variables in very verbose output.
- Runtime environment tests validate that `cargo run` exposes only target-local linker search paths and sorts them deterministically before spawning the binary.
- The macOS-only case checks fallback dynamic loader behavior by moving a built shared library into `~/lib` and verifying that reruns still work via `DYLD_FALLBACK_LIBRARY_PATH`.

## Dependencies
- Internal prelude macros/traits from `crate::prelude::*`.
- `cargo_test_support` project construction and manifest helpers.
- `cargo_util::paths::dylib_path_envvar` for OS-specific library path inspection.
- Platform cfg gating for the macOS-specific loader-path regression.

## Integration points
- Cargo target resolution logic for bins/examples across plain packages and workspaces.
- Manifest parsing for `default-run`, `autobins`, and `autoexamples`.
- CLI argument parsing and help rendering for invalid combinations and unsupported flags.
- Profile selection (`dev` vs `release`) and resulting output directory conventions.
- Runtime spawn path handling, especially when launched from `target/debug`.
- Dynamic library path propagation between Cargo’s build planning and process execution layers.

## Risks
- The file is assertion-heavy on human-facing diagnostics; even small wording/help-text changes can cause widespread churn without semantic breakage.
- Example autodiscovery behavior is edition-sensitive and historically changed, so resolver or manifest-default updates can easily regress these expectations.
- Workspace ambiguity errors are brittle because they encode package lists and help ordering.
- The library path tests depend on deterministic sorting and path filtering, which can regress if linker-search normalization changes.
- The macOS fallback test is environment-sensitive and may fail if host loader defaults or CI layout assumptions shift.

## Test/build signals
- Success paths assert `[COMPILING]`, `[FINISHED]`, and `[RUNNING]` lines plus binary output, confirming both build and spawn phases.
- Failure paths assert precise exit codes (`1` for process failure, `101` for Cargo usage/config errors) and detailed help text.
- File existence checks such as `p.bin("foo").is_file()` and `p.release_bin("foo").is_file()` confirm artifact placement.
- Runtime assertions inside generated binaries validate forwarded arguments and propagated environment variables.
- Workspace/package-selection cases use stderr snapshots as the main signal that resolution and diagnostics stayed stable.
