# Research: sources/cargo/tests/testsuite/metadata.rs

## Purpose
This testsuite file validates `cargo metadata` output across a wide spread of manifest shapes and resolver scenarios. It acts as a contract test for Cargo's JSON schema, package/target discovery, workspace handling, dependency graph encoding, unstable feature gates, path handling, and error messages.

## Important APIs/Data Structures
- `project()`, `.file(...)`, `.build()`: synthesize temporary packages and workspaces.
- `Package::new(...).publish()`: seeds the mock registry with dependency graphs and version histories.
- `p.cargo("metadata ...")`: runs the command under test with options like `--no-deps`, `--format-version 1`, `-Z bindeps`, or `-Z public-dependency`.
- `with_stdout_data(...).is_json()`, `with_stderr_data(...)`, `with_status(...)`: encode expected structured output and failure text.
- `run_json()` and `serde_json::json!`: inspect selected JSON fields programmatically when full snapshot matching is unnecessary.
- Metadata payloads under test include `packages`, `resolve.nodes`, `deps.dep_kinds`, `workspace_members`, `workspace_default_members`, `target_directory`, and `build_directory`.

## Control Flow
The file is a long sequence of independent `#[cargo_test]` cases. Most follow the same pattern: create a project or workspace, optionally publish registry packages, run `cargo metadata`, then compare the resulting JSON or diagnostics against expected snapshots. Specific clusters cover simple package metadata, dependency resolution and renaming, workspace metadata propagation, artifact dependencies, path-based manifests, edition/default-run/rust-version fields, platform filtering, dep-kind encoding, non-UTF-8 path rejection, TOML datetime encoding, and ensuring `CARGO_BUILD_TARGET` does not perturb metadata output.

## Dependencies
- `crate::prelude::*` for the cargo test harness and fluent assertions.
- `cargo_test_support::{project, basic_bin_manifest, basic_lib_manifest, main_file, paths, rustc_host, str}` for fixture construction and output matching.
- `cargo_test_support::registry::Package` for mock registry state.
- `serde_json::json` for targeted JSON field assertions.

## Integration Points
This file exercises Cargo's manifest parser, workspace member discovery, resolver graph serialization, artifact dependency plumbing, unstable feature gates like `bindeps` and `public-dependency`, and CLI argument handling for `--manifest-path`, `--filter-platform`, and `--format-version`. The snapshots tie the external JSON contract to Cargo internals, so changes here usually reflect user-visible behavior changes.

## Risks
The biggest maintenance risk is brittle snapshot drift: small schema changes, path normalization changes, or resolver ordering changes can invalidate many assertions. The file also encodes unstable behavior such as artifact dependencies and public dependencies, so feature-gate evolution can require broad updates. Because it is very large, gaps are easy to introduce when adding new metadata fields without extending all relevant scenarios.

## Test/Build Signals
Signals are almost entirely assertion-driven: exact JSON snapshots, selected field equality checks, expected warnings/errors, and status-code checks. Several tests explicitly confirm edge behavior such as invalid manifests, invalid UTF-8 paths, unsupported format versions, and config-sensitive fields like `build-dir`, making this file a strong regression suite for the `cargo metadata` command.
