# Research: sources/cargo/tests/testsuite/pkgid.rs

## Purpose
This file tests `cargo pkgid` and the broader `PackageIdSpec` formatting contract. It verifies how Cargo identifies local, registry, and git packages, how it reports ambiguity and near matches, and whether the same package ID string is reused consistently across machine-readable interfaces.

## Important APIs/Data Structures
- `cargo pkgid` is the primary CLI under test.
- `PackageIdSpec` formatting is exercised indirectly through command arguments like `foo`, `two-ver@0.2`, or file/URL-like inputs.
- `assert_e2e` compares normalized outputs across `pkgid`, `check --message-format=json`, `cargo metadata`, and SBOM files.
- `git::new_repo` and registry `Package::new(...).publish()` create conflicting sources and versions.
- `PathBuf` is used to derive the generated `.cargo-sbom.json` path next to the built binary.

## Control Flow
The suite begins with local path packages, showing canonical `path+...#version` output and specialized diagnostics when a user passes something that looks like a file path instead of a package ID. It then covers registry packages, including similar-name help and ambiguous or incomplete versions. The git-focused test constructs a case where two references to the same repo at different revisions share the same crate version, demonstrating that `cargo tree` can display both while `pkgid xyz` remains ambiguous. The final test is a contract test: it captures the `pkgid` output and asserts that the exact same ID string appears in JSON compiler messages, `cargo metadata`, and generated SBOM contents.

## Dependencies
- `crate::prelude::*` for the test harness.
- `cargo_test_support::{basic_bin_manifest, basic_lib_manifest, project, str}` for local packages and snapshots.
- `cargo_test_support::compare::assert_e2e` for normalized cross-output comparisons.
- `cargo_test_support::git` and registry support for source diversity.

## Integration Points
- CLI package selection and ambiguity diagnostics.
- Package identity rendering for path, registry, and git sources.
- `cargo check --message-format=json`, `cargo metadata`, and `cargo build -Zsbom` output schemas.
- Lockfile generation, because some pkgid lookups rely on fully resolved dependency graphs.

## Risks
- Package ID formatting is a cross-surface contract; changing it in one place without the others breaks tooling compatibility.
- Ambiguity diagnostics are sensitive to resolver output ordering and pretty-print choices.
- The SBOM consistency check covers a relatively new integration point, so schema or formatting changes can ripple here.
- Git source identity is subtle when revision, branch, and version all contribute differently to user-visible specs.

## Test/Build Signals
- Success cases assert exact canonical IDs such as `path+[ROOTURL]/foo#0.1.0` or `registry+...#crate@version`.
- Error cases assert actionable help text, including suggestions for similar names or more specific version qualifiers.
- The final consistency test is stronger than a normal snapshot because it verifies equality across four different Cargo output channels.
