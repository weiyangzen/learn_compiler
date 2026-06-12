# Research: sources/cargo/tests/testsuite/install.rs

## Purpose
This file is the main regression suite for `cargo install` and `cargo uninstall`. It exercises registry, path, git, workspace, configuration, dry-run, target, lockfile, error-reporting, and tracker-maintenance behavior. The file acts as a behavioral contract for the end-user CLI, especially around how install sources are selected and how installed binaries are recorded or removed.

## Important APIs/Data Structures
- `pkg(name, vers)`: helper that publishes a simple library-plus-binary package into the dummy registry.
- `cargo_process(...)`: the central harness entry point for invoking Cargo and asserting stderr/stdout/status.
- `assert_has_installed_exe`, `assert_has_not_installed_exe`, `exe`: helpers for validating installed binaries under Cargo home.
- `project`, `project_in`, `basic_manifest`, `git::repo`, `registry::init`, `cross_compile`, `symlink_supported`: test-support builders used to create local, git, registry, and workspace fixtures.
- `ProcessBuilder` and `ProcessError`: used in the running-binary uninstall scenario to spawn an installed executable and observe platform-specific removal behavior.
- `assert_tracker_noexistence`: local helper near the end of the file that verifies `.crates.toml` and `.crates2.json` no longer contain a removed install record.

## Control Flow
The file is structured as a large catalog of independent `#[cargo_test]` cases.
- Early tests validate basic CLI parsing and happy-path installs: single package, duplicate package names on one command line, JSON message format, custom index selection, multi-package partial failure, and version selection.
- A second group validates source selection and path semantics: `--path`, current-directory behavior, relative install roots, precedence among `--root`, `CARGO_INSTALL_ROOT`, config files, and default Cargo home.
- Mid-file scenarios cover package content selection: packages with multiple binaries or examples, `--bin` filtering, automatic binary/example detection, and conflicts when multiple packages export the same names.
- Additional groups cover replacement and force behavior, compile failures, install listing and uninstall variants, subcommands, workspace root selection, lockfile handling, target/native vs foreign installs, git installs, patched workspaces, sparse registry installs, and registry-vs-local ambiguity.
- The tail of the file focuses on edge and cleanup cases: MSRV failures, uninstalling a running binary, `--dry-run` semantics including orphan-removal simulation, and malformed package names or mistaken Unicode dashes.

## Dependencies
- Standard library modules: `env`, `fs`, `OpenOptions`, `Path`, `PathBuf`, `thread`.
- Test harness imports from `crate::prelude::*` and `crate::utils`.
- `cargo_test_support` modules for registry publication, git fixtures, path helpers, manifest builders, comparisons, executable assertions, and feature-gated cross-compilation utilities.
- `cargo_util` process helpers for launching binaries directly in platform-sensitive cases.

## Integration Points
- Integrates directly with Cargo's install front-end: argument parsing, source resolution, version solving, build invocation, install-root computation, and uninstall bookkeeping.
- Validates interaction with persistent install trackers under Cargo home, especially after uninstall or dry-run scenarios.
- Exercises Cargo's integration with workspace manifests, local `.cargo/config.toml`, environment variables, git checkouts, registry indices, sparse registries, and lockfile propagation.
- Confirms user-facing diagnostics and help text for misuse cases, including toolchain syntax, URL misuse, bad paths, unsupported version spellings, and package-name validation.

## Risks
- This is a very broad suite file; behavior drift can hide inside output wording changes because many assertions match exact stderr snapshots.
- The file mixes platform-neutral and platform-specific behavior. Running-binary uninstall semantics intentionally diverge on Windows versus non-Windows.
- Because helper coverage is broad rather than deeply abstracted, future contributors may add new install modes without extending all relevant scenario families: tracker updates, path precedence, dry-run cleanup, and multi-package summaries are especially easy to miss.
- The large size raises maintenance risk: overlapping tests can make it hard to tell which scenario is the authoritative regression for a given install edge case.

## Test/Build Signals
- Positive signals include explicit assertions on compiled/install logs, installed executable presence, uninstall removal, and JSON artifact output for `--message-format=json`.
- Negative signals include status `101` or `1` for parse/build/install errors, plus tailored diagnostics for MSRV, invalid names, missing manifests, yanked or ambiguous packages, and dry-run aborts.
- The suite checks side effects, not just logs: binaries must exist or not exist, trackers must be absent after uninstall, and dry-run must avoid mutating installed state.
