# Research: sources/cargo/tests/testsuite/cross_publish.rs

## Purpose
This file verifies that packaging and publishing with `--target` work correctly. It focuses on Cargo's verification step during `package` and `publish`, ensuring the crate is compiled against the requested target before archiving or uploading.

## Important APIs/Data Structures
- `project()` and `.file(...)`: builds a minimal package whose runtime assertion depends on the alternate target architecture.
- `cross_compile::alternate()` and `alternate_arch()`: supplies the target triple and expected architecture string.
- `p.cargo("package --target")` and `p.cargo("publish")`: exercise local packaging and registry-backed publish flows.
- `registry::RegistryBuilder::new().http_api().build()`: creates the fake remote registry needed for `publish`.
- `replace_crates_io(...)`: rewires the publish destination to the test registry.
- `publish::validate_crate_contents(...)`: inspects the generated `.crate` tarball contents.
- `str!` stderr fixtures: enforce packaging, verifying, compiling, uploading, and published phase ordering.

## Control Flow
Each test first exits early if cross-compilation is disabled. It then creates a package whose main source asserts the alternate architecture, selects the alternate target, and runs either `cargo package --target <triple>` or `cargo publish --target <triple>`. The package path checks the produced tarball contents, while the publish path also validates the registry handshake and upload lifecycle.

## Dependencies
- `crate::prelude::*` for the harness.
- `crate::utils::cross_compile::disabled` for target gating.
- `cargo_test_support::{cross_compile, project, publish, registry, str}` for target setup, registry emulation, archive validation, and fixture matching.
- `std::fs::File` for opening the packaged crate archive.

## Integration Points
The suite touches Cargo's packaging pipeline, the verification build performed from `target/package/<crate-version>`, registry replacement plumbing, and publish-time waiting/status messages. It ensures `--target` flows through packaging and remote publishing, not just ordinary builds.

## Risks
These tests depend on the verification build being target-aware; a regression could leave packaging succeeding while target compilation is never exercised. The publish test also depends on remote registry protocol behavior and user-facing status text, so refactors in publish UX can invalidate the expected transcript. Because the target binary is not executed here, the main protection is that the verification compilation occurs with the requested target.

## Test/Build Signals
Success signals are ordered stderr phases such as `[PACKAGING]`, `[VERIFYING]`, `[COMPILING]`, `[UPLOADING]`, and `[PUBLISHED]`, plus a tarball whose contents exactly include manifest, lockfile, and source entries. Failures would surface as missing target verification, archive content drift, or publish transcript mismatches against the registry mock.
