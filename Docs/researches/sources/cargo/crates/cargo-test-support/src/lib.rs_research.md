# Research: sources/cargo/crates/cargo-test-support/src/lib.rs

## Purpose
Serves as the main entry point for Cargo’s integration-test framework, combining project fixture creation, hermetic process execution, assertion plumbing, environment sanitization, rustc introspection, and assorted utility helpers.

## Important APIs/Data Structures
- Re-exports `cargo_test`, `ProcessBuilder`, `snapbox`, and helper macros.
- `t!` and `panic_error` standardize panic-heavy error reporting.
- `ProjectBuilder` and `Project` model throwaway Cargo projects and related filesystem/query helpers.
- `Execs` models an executable expectation: process builder plus expected status/stdout/stderr matching rules.
- Extension traits `ChannelChangerCommandExt`, `TestEnvCommandExt`, and `ArgLineCommandExt` adapt process builders and snapbox commands to Cargo test needs.
- Utility functions include `project`, `process`, `git_process`, `rustc_host`, `is_nightly`, `target_spec_json`, retry/time helpers, and dep-info assertions.

## Control Flow
- `project()`/`ProjectBuilder` accumulate files and symlinks, create a default manifest if needed, materialize the tree, and optionally backdate mtimes for coarse filesystems.
- `Project` methods derive paths, URLs, build artifacts, and process builders rooted in the project sandbox.
- `execs()` creates a default `Execs` with exit code `0` and `compare::assert_e2e` redactions.
- Callers configure `Execs` expectations, then `run` or `run_json`; internally `match_process` executes the command, normalizes `ProcessError` into output when possible, and `match_output` applies status checks plus snapshot/contains/negative assertions.
- `TestEnvCommandExt::test_env` strips ambient Cargo and developer-specific environment variables, re-roots `HOME` and `CARGO_HOME`, constrains Cargo behavior, and optionally rewrites `PATH` to bypass the rustup wrapper.
- Rustc metadata is cached in `OnceLock`/`LazyLock` for host and channel checks.
- Miscellaneous helpers support symlink probing, timeout/retry patterns, deterministic mtime validation, and binary dep-info parsing.

## Dependencies
- Internal modules `compare`, `containers`, `cross_compile`, `git`, `install`, `paths`, `publish`, `registry`
- `anyhow`, `cargo_util`, `snapbox`, `url`, `glob`, `filetime`
- `std::{env, fs, os, process, sync, thread, time}`

## Integration Points
- `cargo_test` from the sibling proc-macro crate injects calls into [src/paths.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/paths.rs), making this crate the runtime half of the test attribute.
- `Execs` delegates comparison work to [src/compare.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/compare.rs).
- Project, git, publish, and registry helpers are intended to be composed directly in Cargo integration tests.
- Build-script configuration and environment variables influence `is_coarse_mtime`, `is_nightly`, and cross-target support.

## Risks
- The module is intentionally panic-oriented; this is appropriate for tests but makes failure modes abrupt and highly coupled to assertion wording.
- `TestEnvCommandExt` removes a long list of environment variables; adding new Cargo or toolchain environment knobs elsewhere can create hidden leaks if not mirrored here.
- `Execs::Drop` panics if a configured command was never run, which is useful but can surprise maintainers during refactors.
- The file is large and cross-cuts many concerns, so changes here can have very wide behavioral impact.

## Test/Build Signals
- This file underpins most of Cargo’s integration tests, so failures tend to be broad and high-signal.
- It contains a self-test for `retry_fails`, but most validation is indirect through downstream tests using project fixtures and `Execs`.
