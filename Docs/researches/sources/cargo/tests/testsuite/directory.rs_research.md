# Research: sources/cargo/tests/testsuite/directory.rs

## Purpose
This file tests Cargo directory sources, especially vendored registries configured via `[source]` replacement. It verifies normal resolution, installation, checksum validation, source replacement from crates.io or git, workspace-relative directory locations, and diagnostic quality around root-dir handling.

## Important APIs/Data Structures
- `setup()`: writes `.cargo/config.toml` so crates.io is replaced with a local directory source at `index/`.
- `VendorPackage` and `Checksum`: local helper types that construct vendored package directories and the `.cargo-checksum.json` metadata Cargo expects.
- `disable_checksum()` and `no_manifest()`: helper methods for edge cases such as git replacements or non-package junk entries.
- `cargo_process("install ...")`: used instead of a project-local command when testing `cargo install`.
- `Package::new(...).publish()` and `git::new(...)`: create upstream registry/git sources before replacing them with a directory source.
- `ProjectBuilder::new(paths::root())`: used in root-dir diagnostics tests that place manifests away from the synthetic home root.

## Control Flow
The file first establishes the happy path: resolution and install from a directory source, then optional-dependency handling. It then moves through failure and integrity cases such as missing packages, multiple available versions, mismatched replacement checksums, mutated vendored files, and missing required versions. The back half checks more subtle integration behavior: replacing an already-locked crates.io or git source without rewriting `Cargo.lock`, requiring an existing lockfile before a git source can be redirected to vendored code, using a vendored directory from a sibling workspace location, and verifying `-Zroot-dir` affects diagnostics and `file!()` output as intended.

## Dependencies
- `crate::prelude::*` and `crate::utils::cargo_process`.
- `cargo_test_support::{ProjectBuilder, basic_manifest, project, paths, t}`.
- `cargo_test_support::registry::{Package, cksum}` and `cargo_test_support::git`.
- `serde::Serialize` plus `std::{collections::HashMap, fs, str}` for checksum-file generation and fixture manipulation.

## Integration Points
This suite touches Cargo source replacement, vendor layout validation, lockfile checksum semantics, install resolution, git source overrides, workspace/config path resolution, and root-dir-relative diagnostics. It is one of the denser testsuite files because directory sources sit at the boundary between registry behavior and plain filesystem packages.

## Risks
Directory sources are vulnerable to silent integrity regressions: a bad checksum policy could allow tampered vendored code, while an overly strict policy can break legitimate source replacement flows. The git replacement cases are especially delicate because Cargo must preserve lockfile identity across source substitutions. The root-dir tests also depend on path rendering details that can change if diagnostic normalization is refactored.

## Test/Build Signals
Success signals include normal `[LOCKING]`, `[CHECKING]`, `[INSTALLING]`, and `[INSTALLED]` transcripts against `directory source ... (which is replacing registry 'crates-io')`, plus unchanged lockfiles across replacement scenarios. Failure signals include missing-package errors, checksum mismatch diagnostics for packages or individual files, lockfile prerequisite errors for git replacements, and root-dir-relative paths in compiler diagnostics or `file!()` output.
