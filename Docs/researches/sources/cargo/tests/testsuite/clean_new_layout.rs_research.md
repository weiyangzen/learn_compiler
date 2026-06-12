# Research: sources/cargo/tests/testsuite/clean_new_layout.rs

**Purpose**

This file mirrors the `cargo clean` coverage from `clean.rs`, but targets Cargo's experimental new build directory layout. Its role is to prove that package-scoped cleanup, safety checks, profile selection, doc cleanup, and dry-run output still behave correctly when artifact placement changes under `-Zbuild-dir-new-layout`.

**Important APIs/Data Structures**

- The suite reuses the same project-construction APIs as `clean.rs`.
- Every cargo invocation that exercises the new layout appends `-Zbuild-dir-new-layout` and calls `masquerade_as_nightly_cargo(&["new build-dir layout"])`.
- Artifact discovery helpers are adapted to the new layout: `get_build_artifacts` searches under `target/debug/build`, and `get_fingerprints_without_hashes` now reads unit-directory names directly instead of trimming hashes from `.fingerprint`.
- `assert_all_clean` again uses `walkdir::WalkDir` with a small allowlist of metadata files.

**Control Flow**

The file keeps the same scenario ordering as the legacy layout suite: basic clean, cleaning from subdirectories, package-specific cleanup, release/doc/build-script handling, dependency cleanup, all-target cleanup, package ID matching, dry-run behavior, and target-dir safety checks. The control-flow difference is that every meaningful build/clean step is routed through the nightly-only layout flag, and artifact assertions point at new-layout paths such as `target/debug/build/<pkg>/<hash>/out`.

**Dependencies**

- Internal prelude and test harness macros.
- `cargo_test_support` project, registry, git, host-target, and output helper APIs.
- `glob`, `walkdir`, `std::env`, and `std::path`.

**Integration Points**

- Verifies that `cargo clean` understands the unstable build-dir layout used by Cargo internals.
- Checks that new-layout artifact placement still supports package filtering, `--target`, `--release`, `--doc`, and verbose/dry-run reporting.
- Reuses the same safety model around explicit `--target-dir` plus `CACHEDIR.TAG`.

**Risks**

- This suite is effectively a shadow copy of `clean.rs`; changes made to one file but not the other can leave the old and new layouts semantically inconsistent.
- The new layout relocates many artifacts under `target/debug/build`, so stale path assumptions can silently weaken cleanup validation.
- Because all coverage is behind nightly masquerading, stable-only regressions in shared code paths would not be caught here.

**Test/Build Signals**

- Expected stderr still centers on `[REMOVED]`, `[SUMMARY]`, warnings, and package-ID diagnostics.
- Filesystem checks focus on new-layout directories and on root outputs like `target/debug/libfoo.rlib`.
- Build-script rerun assertions verify that cleaning removes the generated `out` payload so the next build reconstructs it from scratch.
