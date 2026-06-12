# Research: sources/cargo/tests/testsuite/fix.rs

## Purpose

This file is the broad integration test suite for `cargo fix`. It validates that Cargo can collect compiler suggestions, apply them to source files and manifests, and preserve safety constraints around VCS state, broken builds, workspace selection, edition migration, script manifests, and pathological diagnostics. The file mixes "happy path" fix application tests with regression tests for previously reported bugs in rustfix, manifest migration, proc-macro interactions, path handling, duplicate suggestions, and workspace concurrency.

## Important APIs/data structures

- `#[cargo_test]`: marks each function as a test case in Cargo's test harness.
- `project()`: constructs isolated fixture workspaces by writing manifests, sources, examples, tests, scripts, and nested packages.
- `p.cargo("...")`: creates a command builder for invoking Cargo subcommands under test, primarily `fix`, `check`, `build`, `test`, `fetch`, and `vendor`.
- Command-builder assertions such as `.with_stderr_data(...)`, `.with_stdout_data(...)`, `.with_status(...)`, `.with_stderr_contains(...)`, and `.run()`: define expected build/fix signals.
- Fixture mutators like `.file(...)`, `.build()`, `.cwd(...)`, `.env(...)`, `.env_remove(...)`, `.change_file(...)`, `.read_file(...)`, `.build_dir().rm_rf()`: express preconditions, runtime configuration, and postconditions.
- `cargo::core::Edition`: drives edition-sensitive tests through `LATEST_STABLE`, `LATEST_UNSTABLE`, and `previous()`.
- `cargo_test_support::git::{self, init}`: creates repositories and staged/dirty states for VCS safety checks.
- `cargo_test_support::registry::{Package, Dependency}`: publishes dummy registry crates to exercise resolver and dependency migration behavior.
- `assert_e2e`: compares final file contents exactly when formatting preservation matters.
- `tools::echo_wrapper()` and `tools::wrapped_clippy_driver()`: simulate `RUSTC_WRAPPER`, `RUSTC_WORKSPACE_WRAPPER`, and Clippy-specific invocation paths.

The file has no custom structs or enums. Its "data structures" are mostly inline manifests, inline source strings, and expected stderr snapshots that encode the contract for `cargo fix`.

## Control flow

Each test follows the same high-level loop:

1. Build a temporary package or workspace with `project()`.
2. Run `cargo fix` or a related Cargo command under a specific combination of flags and environment variables.
3. Assert on process status, stderr/stdout, and often the rewritten file contents.

The suite is organized by behavior clusters rather than explicit modules:

- Basic fix application: tests like `fixes_extra_mut`, `fixes_two_missing_ampersands`, `fix_two_files`, `fix_features`, and `rustfix_handles_multi_spans` confirm compiler suggestions are applied and leave code buildable.
- Safety boundaries: `do_not_fix_broken_builds`, `fix_broken_if_requested`, `do_not_fix_tests_by_default`, and the VCS tests verify when Cargo refuses to edit files unless flags like `--broken-code`, `--all-targets`, `--allow-no-vcs`, `--allow-dirty`, or `--allow-staged` are supplied.
- Workspace and dependency scope: `fix_path_deps`, `do_not_fix_non_relevant_deps`, `doesnt_rebuild_dependencies`, `fix_shared_cross_workspace`, `only_warn_for_relevant_crates`, `fix_in_dependency`, and `fix_in_rust_src` check which files and crates may be rewritten.
- Edition/idiom migration: `prepare_for_2018`, `prepare_for_latest_stable`, `prepare_for_unstable`, `fix_edition_2021`, `fix_idioms`, `fix_tests_with_edition`, `fix_tests_with_edition_idioms`, and later 2024/future-edition tests verify manifest updates, source rewrites, warnings for already-latest editions, and nightly-gated flows.
- Manifest migration and scripts: `migrate_project_to_package`, `migrate_removes_project`, `migrate_rename_underscore_fields`, `remove_ignored_default_features`, and the `-Zscript` tests assert TOML key rewriting, frontmatter insertion, and script manifest normalization.
- Diagnostic and regression handling: `fix_overlapping`, `fix_only_once_for_duplicates`, `abnormal_exit`, `fix_with_run_cargo_in_proc_macros`, `non_edition_lint_migration`, `shows_warnings_on_second_run_without_changes`, and color-output tests capture fragile rustfix and compiler-output edge cases.

Many tests intentionally rerun `cargo fix`, `cargo check`, or `cargo test` after the rewrite to prove the new source remains valid and the diagnostic behavior is stable across repeated invocations.

## Dependencies

- Internal harness imports from `crate::prelude::*` and `crate::utils::tools`.
- Cargo internals via `cargo::core::Edition`.
- `cargo_test_support` helpers for project creation, git setup, dummy registry publishing, path discovery, string snapshot matching, and exact file comparison.
- The underlying toolchain behavior of `cargo fix`, rustc diagnostics, rustfix application, Cargo resolver logic, edition migration logic, VCS detection, and nightly feature gates.

Some tests also depend on:

- Git being available for dirty/staged repository checks.
- Nightly simulation through `.masquerade_as_nightly_cargo(...)`.
- Published dummy registry packages to model resolver-v2 and workspace dependency rewrites.

## Integration points

- Cargo command-line surface: `fix`, `check`, `build`, `test`, `fetch`, `vendor`, `rustc`, and `-Zscript`/`-Zfix-edition`.
- Rustc diagnostic JSON and rustfix suggestion application, including multi-span suggestions and duplicate or overlapping edits.
- Manifest editing logic for edition transitions, old `[project]` table migration, underscore-to-hyphen key normalization, and workspace dependency cleanup.
- VCS integration, especially Git dirty/staged/untracked detection and ignored-file handling.
- Wrapper tooling through `RUSTC`, `RUSTC_WRAPPER`, and `RUSTC_WORKSPACE_WRAPPER`.
- Registry, vendoring, sysroot/rust-src path filtering, and proc-macro compilation behavior.

This file effectively acts as an end-to-end contract between Cargo's fix pipeline, rustc diagnostics, rustfix application, manifest migration, and workspace orchestration.

## Risks

- High snapshot sensitivity: many tests assert exact or semi-exact stderr text, so compiler wording or Cargo logging changes can break them without semantic regressions.
- Edition drift: tests using `Edition::LATEST_STABLE` and `LATEST_UNSTABLE` are intentionally time-sensitive and must evolve with new editions.
- Toolchain coupling: proc-macro behavior, rustc suggestion shapes, wrapper semantics, and resolver reports can change as rustc/Cargo internals evolve.
- Platform variance: some expectations use unordered or partial matching to tolerate path and ordering differences, but line endings, path normalization, and process-exit formatting still pose cross-platform risk.
- Nightly-gated coverage: future-edition and script tests are guarded, so stable CI does not exercise those paths continuously.
- Fake-diagnostic regressions: tests simulating invalid suggestions into `CARGO_HOME` or rust-src encode defensive behavior against rustc bugs; removing those guards could reintroduce destructive edits outside the workspace.

## Test/build signals

- Successful fix runs usually emit `[CHECKING]`, optional `[MIGRATING]`, one or more `[FIXED]` lines, then `[FINISHED]`.
- Refusal paths emit `[ERROR]` with actionable guidance such as `--allow-no-vcs`, `--allow-dirty`, `--allow-staged`, or `--broken-code`.
- Edition migration tests signal manifest/file upgrades through `[MIGRATING] Cargo.toml from ...` and `[MIGRATING] <file> from ...`.
- Post-fix validation is often implicit in follow-up `cargo check` or `cargo test` runs and explicit `read_file`/`assert_e2e` comparisons.
- Warning-preservation tests confirm `cargo fix` still surfaces rustc warnings even when no edits occur or after edits have already been applied.
- Regression tests for wrappers, proc macros, vendored dependencies, and script manifests treat absence of crashes or refusal to rewrite external sources as the key success signal.
