# Research: sources/cargo/tests/testsuite/build_dir.rs

## Purpose
This file is a targeted layout-validation suite for the unstable `build.build-dir` configuration and the newer split between intermediate build state and user-facing target artifacts. Instead of re-testing compiler correctness, it checks whether Cargo places lockfiles, fingerprints, generated outputs, temporary files, docs, packaged crates, and uplifted artifacts in the expected directories under combinations of config values, templates, and commands.

## Important APIs/Data Structures
- `project()` creates isolated workspaces with `.cargo/config.toml` containing `build-dir` and `target-dir` settings.
- The dominant assertion primitive is `CargoPathExt::assert_build_dir_layout(...)`, fed with `str![[...]]` layouts containing placeholders such as `[ROOT]`, `[HASH]`, and `[EXE]`.
- Helper assertions defined locally are `assert_exists`, `assert_not_exists`, `assert_exists_patterns_with_base_dir`, `assert_exists_patterns`, and `assert_exists_pattern`; they validate concrete paths and glob patterns.
- `parse_workspace_manifest_path_hash(hash_dir: &PathBuf) -> PathBuf` is the most significant local helper. It decodes the two-level `{workspace-path-hash}` directory structure, validates the expected `2 + 14` hash split, and returns the inner hash directory for later layout assertions.
- External fixtures include `Package` and `RegistryBuilder` for registry-backed dependency and publish/package tests, plus platform constants `DLL_PREFIX`, `DLL_SUFFIX`, and `EXE_SUFFIX` for artifact-name portability.

## Control Flow
- The file begins with baseline placement tests for binaries and libraries in debug and release modes, confirming intermediates land in `build-dir` while final artifacts are uplifted into `target-dir`.
- It then checks fallback and override behavior: defaulting to `target/` when `build-dir` is unset, honoring `CARGO_BUILD_BUILD_DIR`, and routing build-script `OUT_DIR` output plus `CARGO_TARGET_TMPDIR` data into the build directory.
- The middle section expands coverage across command families. Examples and benches compile in `build-dir`; docs and rustdoc JSON appear in `target-dir`; `cargo package`, `publish`, `clean`, `--timings`, and future-incompat reports each assert their own placement contract.
- Another cluster validates template expansion for `build.build-dir`, including successful variables (`{workspace-root}`, `{cargo-cache-home}`, `{workspace-path-hash}`), helpful typo suggestions, and hard failures for invalid variables or unmatched braces.
- The later tests cover symlink-stable workspace hash generation, artifact dependencies (`-Z bindeps`) exposing build-dir-based environment paths, and compatibility with the internal `__CARGO_DEFAULT_LIB_METADATA` behavior used by rustc bootstrap and Miri.

## Dependencies
- Uses `crate::prelude::*` and `cargo_test_support::{project, paths, str, prelude::*}` for the test harness and layout assertions.
- Uses `cargo_test_support::registry::{Package, RegistryBuilder}` for external dependency publication and mock registry publishing.
- Uses `glob::glob` in `assert_exists_pattern` to match variable artifact names.
- Uses standard library filesystem traversal in `parse_workspace_manifest_path_hash` and platform artifact suffix constants from `std::env::consts`.
- Most tests require unstable behavior through `.masquerade_as_nightly_cargo(&["new build-dir layout", ...])`, often with `-Zbuild-dir-new-layout` and `-Zfine-grain-locking`.

## Integration Points
- Integrates directly with Cargo’s path-layout logic for `build-dir`, `target-dir`, lock placement, fingerprint directories, build-script run directories, and artifact uplift.
- Integrates with command-specific output subsystems: `doc`, `rustdoc --output-format json`, `package`, `publish`, `clean`, timings reports, and future incompatibility reports.
- Integrates with template expansion and workspace canonicalization, especially `{workspace-path-hash}` behavior across symlinked and non-symlinked invocation paths.
- Integrates with artifact dependencies by checking `CARGO_BIN_DIR_*` and `CARGO_BIN_FILE_*` environment variables point into `build-dir` artifact storage rather than `target-dir`.

## Risks
- This suite is intentionally brittle with respect to directory layout. That is appropriate for a layout contract test, but any internal path migration will require synchronized fixture updates across many cases.
- Several tests depend on nightly-only flags and unstable implementations, so expected layouts may churn before stabilization.
- Platform-specific naming (`.exe`, shared library prefixes/suffixes, dsym behavior) is partially abstracted but still a source of maintenance complexity.
- `parse_workspace_manifest_path_hash` assumes exactly one outer and one inner hash directory entry. If the hashing scheme or directory fan-out changes, template-hash tests will fail even if user-visible behavior remains acceptable.
- The package test documents a known discrepancy: `.cargo-lock` currently lives in `build-dir` rather than `target-dir`, so the file contains an embedded FIXME and should not be read as a fully settled contract.

## Test/Build Signals
- Strong positive signal: layout assertions verify Cargo created the expected fingerprints, lockfiles, intermediates, and uplifted artifacts in the right trees after each command.
- Negative signal: invalid template variables and malformed braces produce explicit status-101 failures with actionable help text about supported variables or near matches.
- Cleanup signal: `cargo clean` is tested both globally and package-selectively, showing whether state is removed from both build and target trees or only for selected packages.
- Path-stability signal: the symlink test proves `{workspace-path-hash}` is based on canonical workspace identity rather than the caller’s current symlinked path.
- External-integration signal: publish/package and registry-backed dependency tests demonstrate that split build/target directories still cooperate with packaging and dependency artifact plumbing.
