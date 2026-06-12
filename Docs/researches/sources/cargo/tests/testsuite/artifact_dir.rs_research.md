# Research: sources/cargo/tests/testsuite/artifact_dir.rs

## Purpose
This file tests Cargo's unstable `--artifact-dir` behavior. It verifies that built artifacts are copied into a user-specified output directory across crate types and platforms, and that the flag's CLI/config behavior matches its intended replacement of the removed `--out-dir`.

## Important APIs/data structures
- `project()` and `basic_manifest(...)`: create simple binaries, libs, and workspaces used to observe artifact copying behavior.
- `check_dir_contents(...)`: platform-switching assertion helper that compares actual directory entries against Linux, macOS, Windows MSVC, and Windows GNU expectations.
- `list_dir(...)`: reads and sorts artifact-directory contents for deterministic assertions.
- `sleep_ms(...)` and `p.change_file(...)`: used in the replacement test to force timestamp-sensitive rebuilds and confirm copied artifacts are refreshed.
- `enable_mac_dsym()`: harness helper that includes `.dSYM` outputs when relevant on macOS.

## Control flow
The suite opens with happy-path cases for binaries, static libraries, dynamic libraries, and rlibs, each building with `-Z unstable-options --artifact-dir out` and validating exactly which files land in `out`. It then checks scoping rules by building a workspace package and confirming only the selected package's binary is copied. Error and compatibility paths follow: attempting to use a file as the artifact directory, re-running builds to ensure copied artifacts are replaced with updated outputs, verifying that build scripts still run but their products are not copied into the artifact directory, loading the artifact directory from `.cargo/config.toml`, rejecting the short `-O` form, rejecting the removed `--out-dir`, and refusing `--artifact-dir` on stable Cargo.

## Dependencies
- `crate::prelude::*` for Cargo test harness integration.
- `cargo_test_support::{basic_manifest, project, sleep_ms, str}` for fixture creation and assertions.
- Standard library modules `std::env`, `std::fs`, and `std::path::Path` for executable suffix handling and directory enumeration.

## Integration points
- Exercises Cargo's command-line parser, nightly feature gating, and config-file loading for `build.artifact-dir`.
- Validates how final artifact copying interacts with platform-specific file naming conventions and debug-symbol sidecars.
- Confirms the feature integrates with workspace package selection and incremental rebuild behavior.

## Risks
- Directory-content assertions are highly platform-specific; any change in emitted sidecar files or naming conventions can break tests even if primary binaries still work.
- The suite does not deeply inspect nested or multiple-target output layouts, so it mostly validates the final copy step rather than the full build graph.
- Because copied outputs are checked via top-level directory listings, regressions in subdirectory structure or metadata preservation would not be caught here.

## Test/build signals
- Success cases use exact directory-content comparisons through `check_dir_contents(...)`.
- `replaces_artifacts` uses process execution of the copied binary before and after a source change to prove the artifact directory is refreshed.
- Failure cases assert concrete diagnostics for invalid directories, unsupported flags, and stable-channel rejection.
- `avoid_build_scripts` uses captured stdout from build scripts plus directory checks to show that builds still execute fully while only final package artifacts are copied.
