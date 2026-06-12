# Research: sources/cargo/tests/testsuite/tool_paths.rs

## Purpose
This file tests configuration and environment variables that tell Cargo which external programs to invoke for linking and running targets. It focuses on precedence rules, path resolution, cfg-based target tables, error reporting for ambiguous config, and warning behavior for malformed environment variables.

## Important APIs/Data Structures
- `rustc_host()` and `rustc_host_env()`: compute the current host triple and its environment-variable-safe form.
- `project()` with `.file(".cargo/config.toml", ...)`: models Cargo config sources for `[target.<triple>]` and `[target.'cfg(...)']`.
- `Project::cargo(...)` plus `Execs` matchers validate full command expansion, especially `[RUNNING]` lines and failure messages.
- `basic_lib_manifest(...)` provides minimal package manifests for linker tests.
- Config data structures under test are TOML `[target]` tables with keys like `linker`, `runner`, `rustflags`, and ignored custom keys.

## Control Flow
The file is a sequence of focused tests grouped around configuration source and precedence:
1. Linker tests:
   - pathless, absolute, and relative linker values,
   - cfg-based linker selection,
   - explicit triple taking precedence over cfg tables,
   - collision errors when multiple cfg tables match,
   - linker selection via `CARGO_TARGET_*_LINKER`.
2. Runner tests:
   - runner usage for `run`, `test`, and `bench`,
   - cfg-based runner tables,
   - env var override of config,
   - collision errors for multiple cfg matches,
   - special handling of the literal `true`,
   - host-target application behavior under `-Z target-applies-to-host`.
3. Validation/warning tests:
   - lowercase target env-var names produce warnings and are ignored,
   - unsupported keys in `[target.'cfg(...)']` tables emit warnings without failing the build.

Most tests create a fixture, run one Cargo command, and assert the exact `rustc` or runner command that Cargo attempted to execute.

## Dependencies
- `crate::prelude::*`
- `cargo_test_support::{basic_lib_manifest, project, rustc_host, rustc_host_env, str}`

## Integration Points
- Exercises `.cargo/config.toml` parsing and merging for target-specific configuration.
- Validates Cargo's process-builder integration with external tool paths.
- Confirms interaction between config files and environment overrides like `CARGO_TARGET_<TRIPLE>_RUNNER` / `..._LINKER`.
- Covers unstable behavior behind `.masquerade_as_nightly_cargo(&["target-applies-to-host"])`.

## Risks
- Assertions are coupled to CLI formatting of executed commands and error wording.
- Relative-path behavior depends on resolving against the config file location, a subtle contract that can easily regress during path-handling refactors.
- Ambiguity detection for multiple matching cfg tables is sensitive to config-merge semantics.
- The suite proves command construction more than actual external-tool success, since many tools are intentionally nonexistent.

## Test/Build Signals
- Strong signals are exact `[RUNNING]` command assertions showing the chosen linker or runner.
- Negative-path signals include:
  - collision errors for multiple matching `cfg(..)` entries,
  - `[NOT_FOUND]` failures for nonexistent runners,
  - warnings for lowercase env vars and unused config keys.
- Relative path tests confirm Cargo canonicalizes tool locations relative to `.cargo/config.toml`, not the invocation CWD.
