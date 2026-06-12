# Research: sources/cargo/tests/testsuite/build.rs

## Purpose
This file is the broad regression suite for `cargo build` and closely related compilation paths. It exercises normal builds, manifest parsing failures, workspace selection, target inference, artifact naming and uplift, environment propagation, wrapper behavior, pipelining, diagnostics formatting, unstable flags, and several regressions around filesystem layout and rebuild invalidation. It also contains one direct API-level test that bypasses the CLI and calls Cargo compilation internals.

## Important APIs/Data Structures
- `project()` and `ProjectBuilder` from `cargo_test_support` build temporary fixture workspaces by chaining `.file(...).build()`.
- `p.cargo(...)` creates an `Execs`-style command harness used throughout the file with assertions like `.with_status(...)`, `.with_stderr_data(...)`, `.with_stdout_data(...)`, `.with_stderr_contains(...)`, and `.run()`.
- `str![[...]]` supplies normalized golden-output fixtures with placeholders such as `[ROOT]`, `[HASH]`, and `[ELAPSED]`.
- `Package`, `git`, `cargo_process`, and `tools::echo_wrapper()` provide published registry crates, git repositories, raw cargo subprocess entry points, and wrapper executables for integration-heavy cases.
- `GlobalContext`, `Workspace`, `CompileOptions`, `UserIntent`, and `cargo::ops::compile` appear in `cargo_compile_api_exposes_artifact_paths()` to validate Cargo’s programmatic compile result and artifact path collections like `result.binaries` and `result.cdylibs`.
- `setenv_for_removing_empty_component(mut execs: Execs) -> Execs` is the only local helper. It rewrites the platform dylib search-path env var from `dylib_path_envvar()` to remove empty path entries before running a command.

## Control Flow
- Nearly every test follows the same pattern: synthesize a workspace, invoke Cargo with a specific argument/environment combination, then assert on exit status, emitted stdout/stderr, produced artifacts, or both.
- Early tests cover baseline behavior and argument parsing: simple builds, symlinked path dependencies inside git worktrees, incremental compilation toggles, and rejection of unsupported short flags or redundant flags.
- A large middle portion stresses manifest and target validation: invalid names, invalid versions, target shape errors, inferred bins/examples/tests, platform-specific dependencies, dependency graph conflicts, and workspace filtering behavior.
- Several clusters validate runtime environment propagation and command construction: `CARGO_PKG_*` variables, library path handling, `RUSTC_WRAPPER` / `RUSTC_WORKSPACE_WRAPPER`, and terminal-width forwarding to `rustc`/`rustdoc`.
- Later tests focus on artifact layout and compiler orchestration: uplifted artifacts, `cdylib` output handling, pipelining, `--message-format`, build graph filtering, signal/crash reporting, and rebuild/freshness edge cases.
- The API-level test diverges from the CLI pattern by constructing `GlobalContext`, opening a `Workspace`, creating `CompileOptions`, calling `cargo::ops::compile`, and asserting that reported binary and cdylib paths exist and contain expected target names.

## Dependencies
- Internal test harness imports come from `crate::prelude::*`, `crate::utils::{cargo_exe, cargo_process, tools}`, and many `cargo_test_support` modules.
- Cargo internals are used directly through `cargo::GlobalContext`, `cargo::core::Workspace`, `cargo::core::compiler::UserIntent`, and `cargo::ops::CompileOptions`.
- Supporting utilities include `cargo_util::paths::dylib_path_envvar`, `cargo_util_terminal::Shell`, `same_file`, and standard-library filesystem/process APIs.
- Some tests depend on platform gates or nightly-only masquerading via `#[cargo_test(nightly, ...)]` and `.masquerade_as_nightly_cargo(...)`.

## Integration Points
- Integrates with Cargo’s CLI parser and execution engine by validating complete end-to-end command behavior for `build`, `check`, `test`, `doc`, `run`, and workspace/package filters.
- Integrates with registry and git plumbing through `Package::publish()` and `git::new/init/repo`, covering path, git, and published dependencies.
- Integrates with compiler-launch plumbing through wrapper executables and by checking environment variables forwarded to child `rustc` and `rustdoc` invocations.
- Integrates with Cargo’s artifact reporting API in the direct `cargo::ops::compile` test, making this file relevant to both CLI and library consumers of Cargo internals.
- Integrates with OS-specific behaviors such as symlinks, dynamic-library search paths, crash signals, dsym/pdb/dwp uplift, and path canonicalization.

## Risks
- This is a very high-surface-area file; broad coverage helps regressions, but failures can be noisy because many tests assert exact stderr fragments and layout details that shift when Cargo messaging changes.
- Platform conditionals are a maintenance risk. Wrapper output quoting, dylib search-path semantics, signal formatting, symlink support, and artifact suffixes vary by OS and toolchain.
- The direct API test couples the suite to unstable internal Cargo data shapes like compile result collections and workspace initialization behavior.
- Golden-output assertions can hide causal intent when the checked text is long; a message-format refactor may break many tests without an actual behavior regression.
- `setenv_for_removing_empty_component` indicates prior flakiness from ambient host environment contamination; similar hidden environment dependencies are likely elsewhere in this suite.

## Test/Build Signals
- Strong positive signals: successful `.run()` for many valid build shapes, executable artifact existence checks, and direct execution of built binaries to verify runtime behavior.
- Strong negative signals: frequent `.with_status(101)` or `.with_status(1)` assertions paired with exact stderr text for manifest, flag, and target-validation failures.
- API signal: `cargo_compile_api_exposes_artifact_paths()` confirms Cargo internals expose compiled artifact paths in `result.binaries` and `result.cdylibs`.
- Rebuild/freshness signal: late-file tests such as renamed artifact rebuilds, target backup exclusion, `-Z no-embed-metadata` invalidation, and output-closing regressions verify nontrivial incremental and process-management behavior.
- Nightly/feature-gated signal: tests using `.masquerade_as_nightly_cargo(...)` document which behaviors are intentionally unstable or feature-gated rather than general stable-contract behavior.
