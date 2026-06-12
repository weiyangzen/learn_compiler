# Research: sources/cargo/tests/testsuite/build_dir_legacy.rs

## Purpose
This tests Cargo's legacy `build.build-dir` behavior by asserting where intermediate build products, final artifacts, reports, and temporary outputs land when `build-dir` is split from `target-dir`. The file focuses on filesystem layout rather than semantic correctness of compilation, and treats path placement as the contract under test.

## Important APIs/Data Structures
- `project()` builds synthetic test workspaces with `Cargo.toml`, sources, `.cargo/config.toml`, and optional `build.rs`.
- `p.cargo(..)` drives Cargo subcommands like `build`, `test`, `doc`, `package`, `publish`, `clean`, `run`, and nightly-only variants.
- `assert_build_dir_layout(...)` is the core assertion helper; it matches expected tree layouts with placeholders such as `[HASH]`, `[EXE]`, and `[ROOT]`.
- Local helpers `assert_exists`, `assert_not_exists`, `assert_exists_patterns_with_base_dir`, `assert_exists_patterns`, and `assert_exists_pattern` support existence and glob-based checks where exact names vary.
- `parse_workspace_manifest_path_hash` decodes the two-level `{workspace-path-hash}` directory structure and validates its shape.
- `RegistryBuilder` and `Package` inject registry-backed crates for publish/package/clean scenarios.

## Control Flow
Most tests follow a fixed pattern:
1. Create a project with explicit `target-dir` and `build-dir` settings or environment overrides.
2. Run one Cargo command.
3. Assert the absence or presence of paths in `target`, `target-dir`, or `build-dir`.
4. For special cases, assert error text for invalid template variables or bracket syntax.

Coverage is organized by artifact class:
- Normal binaries and libraries verify split placement between intermediate outputs in `build-dir` and uplifted artifacts in `target-dir`.
- `build.rs`, `CARGO_TARGET_TMPDIR`, examples, benches, docs, rustdoc JSON, package/publish, timings, future incompat reports, and artifact dependencies each verify their distinct output locations.
- `clean` tests verify whole-tree cleanup and package-specific cleanup behavior.
- Template tests validate `{workspace-root}`, `{cargo-cache-home}`, `{workspace-path-hash}`, typo suggestions, bracket parsing, and symlink-stable hashing.

## Dependencies
- Internal test harness imports from `crate::prelude::*` and `cargo_test_support::{project, paths, prelude::*, str}`.
- Platform constants `DLL_PREFIX`, `DLL_SUFFIX`, and `EXE_SUFFIX` make assertions portable.
- `cargo_test_support::registry::{Package, RegistryBuilder}` supplies registry fixtures.
- `glob::glob` is used by helper assertions for wildcard path matching.

## Integration Points
- Exercises Cargo config parsing for `[build] target-dir` and `build-dir`.
- Verifies interaction with build scripts via `OUT_DIR`, artifact uplift into the final artifact directory, and nightly features like `-Z bindeps` and rustdoc JSON output.
- Connects to Cargo packaging/publishing flows and to cleanup behavior across target/build directories.
- Confirms path-template expansion uses workspace root, Cargo home, and hashed manifest path logic consistently even across symlinked entry paths.

## Risks
- This file is highly path-layout sensitive; internal directory renames or lockfile relocation changes can break many tests at once.
- Several assertions intentionally encode current quirks, such as the `cargo package` FIXME noting `.cargo-lock` appears in `build-dir`.
- Nightly-only and platform-specific tests risk drift when unstable feature behavior changes.
- The symlink/hash tests assume a specific hashed directory shape and may fail if Cargo changes the hash fanout format.

## Test/Build Signals
- Strong positive signal: detailed tree assertions over `.fingerprint`, `deps`, `build`, `doc`, `package`, `tmp`, and artifact-dependency directories.
- Negative signal coverage: invalid template variable names, near-match suggestions, and unmatched braces must emit precise diagnostics.
- Portability signal: library artifact checks branch on MSVC vs non-MSVC naming and use executable/dylib suffix constants.
- Regression signal: `clean`, `publish`, and `artifact_deps` tests validate end-to-end integration rather than only local path computation.
