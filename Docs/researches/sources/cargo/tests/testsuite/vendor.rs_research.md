# Research: sources/cargo/tests/testsuite/vendor.rs

## Purpose
This file is Cargo's end-to-end regression suite for `cargo vendor`. It verifies that vendoring works across registry, alternate-registry, git, local-registry, workspace-inherited metadata, filtering, path normalization, and failure scenarios, with a strong emphasis on producing reusable offline source trees and correct `.cargo/config.toml` replacement instructions.

## Important APIs/Data Structures
- `project()` and `Project` construct ephemeral test workspaces, mutate manifests, and execute Cargo commands.
- `cargo_test_support::registry::{Package, RegistryBuilder, registry}` models dummy registries, published crates, alternate registries, and local registries.
- `cargo_test_support::git` creates git-backed dependencies and tagged revisions for vendoring git sources.
- `str![[...]]`, `with_stdout_data`, `with_stderr_data`, and `with_status` encode exact CLI expectations.
- `assert_e2e` compares generated vendored files against normalized fixtures; `assert_deterministic_mtime` checks reproducible mtimes.
- Helper functions `add_crates_io_vendor_config` and `add_git_vendor_config` encode source replacement config injected back into the test project.

## Control Flow
- Most tests build a synthetic package graph, publish registry or git dependencies, run `cargo vendor --respect-source-config` with optional flags, then inspect generated files or rerun Cargo against the vendored tree.
- Early tests cover baseline behaviors: sample config emission, alternate registries, user-specified vendor paths, and extraction behavior that intentionally differs from packaging exclude rules.
- A large middle section exercises source discovery and normalization for git dependencies, including inferred targets, explicit versioned directories, duplicate repositories, revision changes, hidden-file handling, CRLF preservation, permission preservation, and deterministic file metadata.
- Later tests focus on destructive-update safety and edge handling: deleting stale vendored crates while keeping non-source content, respecting source configuration, local registry support, offline failures, lockfile-selection errors, rename fallback, and recursive filtering of git metadata.

## Dependencies
- Depends on `crate::prelude::*` for the Cargo test harness and `cargo_test_support` for project, registry, git, comparison, filesystem, and path helpers.
- Uses `std::fs` for direct fixture inspection and mutation.
- Integrates indirectly with Cargo code behind `src/bin/cargo/commands/vendor.rs` and `src/cargo/ops/vendor.rs`, plus registry and git source implementations.

## Integration Points
- Validates the contract between `cargo vendor` output and `.cargo/config.toml` source replacement consumption by later `cargo check` runs.
- Exercises alternate registries and local registries, so changes in source ID formatting, auth-free registry plumbing, or source-replacement semantics will surface here.
- Covers git dependency normalization and extraction, making it a regression net for `cargo package` manifest normalization, VCS metadata generation, and file filtering rules.
- Touches lockfile handling, vendored directory cleanup, and reproducibility guarantees that downstream packagers and offline builds depend on.

## Risks
- The file is large and scenario-dense, so behavioral overlap can hide gaps; adding new vendor flags or source kinds without extending this suite risks silent regressions.
- Output assertions are exacting, so benign message churn can cause noisy failures; however, that strictness is intentional for config and diagnostic stability.
- Tests assume the fake registry path by always using `--respect-source-config`; any future setup drift could accidentally reintroduce network access.
- Git and filesystem behaviors are platform-sensitive, especially path normalization, executable bits, CRLF handling, and hidden-directory preservation.

## Test/Build Signals
- Success signals include generated vendor trees, normalized `Cargo.toml` snapshots, and follow-up `cargo check` runs against vendored sources.
- Failure-path assertions check specific statuses and diagnostics for lockfile ambiguity, download failures, and source configuration issues.
- Reproducibility signals come from deterministic mtime checks and stable end-to-end comparisons of vendored manifests and source files.
