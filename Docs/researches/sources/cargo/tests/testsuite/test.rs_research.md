# Research: sources/cargo/tests/testsuite/test.rs

## Purpose
This file is the main behavioral regression suite for Cargo's `test` command. It exercises target selection, output modes, doctests, harness and no-harness execution, workspace behavior, cross-target test execution, panic strategy handling, JSON message formatting, environment propagation, and failure reporting. The file acts as an executable specification for how `cargo test` should compile and run bins, libs, examples, benches, integration tests, and doctests across many edge cases.

## Important APIs/Data Structures
- `#[cargo_test]`: marks each function as an isolated integration-style test managed by Cargo's test harness.
- `project()`: creates a temporary fixture project tree; chained `.file(...)`, `.build()`, `.change_file(...)`, and `.cwd(...)` calls define test inputs.
- `Project::cargo(...)` from the local test utilities: launches Cargo subcommands against the fixture.
- `Execs` assertion builder methods such as `.with_stdout_data(...)`, `.with_stderr_data(...)`, `.with_status(...)`, `.with_stderr_does_not_contain(...)`, `.env(...)`, and `.masquerade_as_nightly_cargo(...)`.
- Registry helpers like `cargo_test_support::registry::Package` publish synthetic crates to the dummy registry to model dependency and feature resolution.
- Utility imports:
  - `cross_compile` and `cross_compile_can_run_on_host` gate cross-target doctest scenarios.
  - `dylib_path_envvar()` is used to verify runtime search path propagation into doctests.
  - `rustc_host` / `rustc_host_env` compute target-specific config and env-var names.
  - `sleep_ms`, `paths`, `fs`, and `str!` support timing, filesystem setup, and normalized output matching.

## Control Flow
Most tests follow a consistent pattern:
1. Build a synthetic project/workspace layout with `project()`.
2. Optionally publish registry crates or write `.cargo/config.toml`.
3. Invoke a Cargo command such as `test`, `test --doc`, `test --no-run`, `test --workspace`, or `check --all-targets`.
4. Assert exact or normalized stdout/stderr and exit status.

The file is organized as many focused test functions rather than shared helper-driven suites. Representative control-flow groups:
- Basic command behavior: simple unit tests, `--release`, quiet/verbose output, repeated invocations, and `--no-run`.
- Target selection: `--bin`, `--test`, `--bench`, `--example`, `--bins`, `--tests`, `--all-targets`, package selection in workspaces, and exclusion behavior.
- Doctest behavior: normal doctests, doctest-only mode, incompatibility with `--no-run` or mixed target selectors, search-path propagation, cross-target doctest ignores/runners, and crate-type restrictions like `staticlib`.
- Failure behavior: failing unit/integration tests, execution failures from bad runners, abnormal exit codes, and `--no-fail-fast` aggregation.
- Output contracts: JSON `compiler-artifact`/diagnostic assertions, verbose environment printing, and rerun hints.
- Profile/platform interactions: `panic=abort`, `cfg(test)` with `harness = false`, dylib/doctest handling, and host-vs-target runner behavior.

Cross-target tests short-circuit with `return` if `cross_compile_can_run_on_host()` is false, preventing false failures on unsupported hosts.

## Dependencies
- Internal test infrastructure:
  - `crate::prelude::*`
  - `crate::utils::cargo_exe`
  - `crate::utils::cross_compile::can_run_on_host`
- `cargo_test_support` for project fixtures, synthetic registries, path helpers, manifests, process assertions, and host metadata.
- `cargo_util::paths::dylib_path_envvar` for dynamic library path verification.
- Standard library `fs` for custom runner config file setup and binary copying.

## Integration Points
- Validates the public CLI contract of `cargo test`, including unstable paths activated with `.masquerade_as_nightly_cargo(...)`.
- Integrates with the dummy registry and local path dependencies to test resolver and compilation planning decisions.
- Covers interaction with Rust tooling:
  - `rustc` invocation flags and profiles.
  - `rustdoc --test` invocation and doctest behavior.
  - target runners and cross-target execution.
- Uses workspace manifests and `.cargo/config.toml` to verify config resolution and runtime environment propagation.

## Risks
- Extremely broad scope means small Cargo behavior changes can invalidate many exact output assertions.
- Tests lean heavily on normalized stderr/stdout snapshots; refactors in message wording or ordering can cause churn without functional regressions.
- Cross-target and runner-dependent cases are environment-sensitive despite helper gating.
- The file duplicates setup patterns across many functions, which improves local clarity but increases maintenance cost when APIs or output formats change.
- Nightly-only branches (`panic-abort-tests`, target-application behavior) can drift if unstable feature semantics evolve.

## Test/Build Signals
- Strong positive signals:
  - Exact assertions for compile/run phases, exit statuses, and rerun hints.
  - JSON assertions validate machine-readable protocol fields like `target.test`, `executable`, and diagnostic explanations.
  - Workspace-CWD tests confirm execution context, not just compilation.
- Important coverage themes:
  - repeated `cargo test` reuse of previous artifacts,
  - doctest execution and filtering,
  - no-harness and panic-abort paths,
  - abnormal process exit handling,
  - env vars such as `CARGO_BIN_EXE_*` and `OUT_DIR`.
- Build behavior is inferred through expected `COMPILING`, `FINISHED`, `RUNNING`, and `DOCTEST` lines rather than direct internal API inspection, so this suite is best read as contract-level validation.
