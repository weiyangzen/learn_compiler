# Research: sources/cargo/tests/testsuite/sbom.rs

## Purpose
This file tests Cargo’s SBOM precursor generation feature. It verifies that `-Zsbom` plus `CARGO_BUILD_SBOM=true` cause Cargo to emit `.cargo-sbom.json` files describing crate graph structure, artifact kinds, feature resolution, build dependencies, artifact dependencies, proc-macro dependencies, and wrapper-visible SBOM paths.

## Important APIs/data structures
- `SBOM_FILE_EXTENSION`: canonical suffix for SBOM precursor files.
- `append_sbom_suffix(link: &PathBuf) -> PathBuf`: local helper that converts a built artifact path into its corresponding SBOM file path.
- `project()` and `registry::Package`: create local and registry-backed dependency graphs with normal, build, artifact, and proc-macro edges.
- `assert_e2e().eq(... .is_json())`: structured JSON comparison helper used for most expectations.
- `masquerade_as_nightly_cargo(&["sbom"])` and, for artifact dependencies, `&["bindeps", "sbom"]`: unlock unstable behavior.

## Control flow
- The first test proves gating behavior: setting `CARGO_BUILD_SBOM=true` without `-Zsbom` yields only a warning, leaves `CARGO_SBOM_PATH` unset in the runtime environment, and writes no SBOM file.
- `simple` establishes the minimal JSON shape for a single binary crate, including root index, target triple, and rustc metadata.
- `with_multiple_crate_types` checks that one package can yield multiple SBOM files and that the `kind` array records multiple crate types for the same package.
- `with_simple_build_script` and `with_build_dependencies` verify that build scripts appear as separate `custom-build` nodes and that build edges are explicitly typed in the dependency list.
- `crate_uses_different_features_for_build_and_normal_dependencies` shows that the same package can appear as multiple SBOM nodes when feature sets differ between build and normal dependency contexts.
- `artifact_dep` extends the model to unstable binary artifact dependencies, where the same registry binary can be depended on both normally and as a build dependency.
- `proc_macro` confirms proc-macro dependencies are represented with `kind: ["proc-macro"]` and linked as build-time dependencies for the consumer.
- `workspace_wrapper` ensures `CARGO_SBOM_PATH` is also propagated through a `RUSTC_WRAPPER`, allowing wrappers to discover generated SBOM files during compilation.

## Dependencies
- `std::path::PathBuf` and `std::fs::read_to_string` for file-path manipulation and JSON inspection.
- Internal prelude, `cargo_test` macro, project helpers, and registry helpers.
- `cargo_test_support::compare::assert_e2e` and `snapbox::IntoData` for normalized JSON assertions.

## Integration points
- Unstable Cargo feature gates `sbom` and `bindeps`.
- Build pipeline emission of per-artifact `.cargo-sbom.json` files.
- Dependency graph serialization, including node indexing, edge kinds, feature sets, and crate kinds.
- Environment propagation of `CARGO_SBOM_PATH` to built binaries and rustc wrappers.
- Rustc metadata capture embedded into the SBOM payload.

## Risks
- The tests lock in the JSON schema shape and edge semantics, so any schema evolution requires coordinated fixture updates.
- Artifact paths and file counts can shift if Cargo changes how many SBOMs it emits per crate-type combination.
- Duplicate-package-with-different-features handling is subtle; normalization changes could merge or split nodes differently.
- Wrapper propagation relies on environment contract details that could be missed during wrapper-path refactors.

## Test/build signals
- Presence or absence of the `.cargo-sbom.json` file is the first gating signal.
- Most cases validate full JSON payloads, making these stronger than log-based tests and useful for catching graph-shape regressions.
- Count-based assertions like `glob(...*.cargo-sbom.json).count()` confirm artifact multiplicity.
- The wrapper case uses stderr from the wrapper (`found sbom`) plus file existence and JSON content to prove end-to-end propagation.
