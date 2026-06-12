# Research: sources/cargo/tests/testsuite/clean.rs

**Purpose**

This file is the broad regression suite for `cargo clean` on the legacy target directory layout. It checks whole-target cleanup, package-scoped cleanup, workspace behavior, doc-only cleanup, release-vs-debug selection, target-dir safety checks, dry-run and verbose output, and edge cases around package ID matching and symlinked target directories.

**Important APIs/Data Structures**

- `project`, `project_in`, `basic_bin_manifest`, `basic_manifest`, `main_file`, `rustc_host`, and `git` from `cargo_test_support` build synthetic projects and repositories.
- `Package::publish()` injects registry dependencies used by package-selection and registry-cleaning tests.
- `get_build_artifacts` uses `glob::glob` with escaped paths to find produced artifacts without depending on exact hashes.
- `get_fingerprints_without_hashes` reads `.fingerprint` entries and strips hash suffixes so assertions can reason about logical package names.
- `assert_all_clean` walks the build tree with `walkdir::WalkDir` and treats a small allowlist of metadata files as acceptable survivors.

**Control Flow**

The file is organized as independent `#[cargo_test]` cases. Most tests follow a stable pattern: create project layout, run `cargo build`/`check`/`doc`, assert specific artifacts exist, run `cargo clean` with a particular flag set, then assert which files or directories remain. Mid-file tests focus on package selection (`-p`, `--workspace`, version-qualified specs). Late-file tests pivot to safety gates around `target` path validation, `CACHEDIR.TAG` verification, symlink handling, and dry-run output behavior.

**Dependencies**

- Internal test harness: `crate::prelude::*`.
- Cargo test support: project builders, fake registry publishing, git fixtures, stderr snapshot helpers.
- Standard library: `std::env`, `std::path`.
- External helpers: `glob` and `walkdir`.

**Integration Points**

- Exercises Cargo's package-ID resolution for `clean -p`.
- Verifies behavior against registry, path, and git dependencies.
- Hits target-dir resolution through CLI flags, `CARGO_TARGET_DIR`, and `.cargo/config.toml`.
- Validates console output contracts for normal, verbose, quiet, and dry-run modes.
- Covers the interaction between `clean` and build-script outputs, docs, release profiles, and workspace membership.

**Risks**

- `assert_all_clean` explicitly tolerates some incremental build-script leftovers, so it documents a known limitation rather than full isolation.
- Several tests depend on platform-specific artifact naming and symlink support; regressions may appear only on a subset of targets.
- The `CACHEDIR.TAG` safety policy is asymmetric: explicit `--target-dir` is strict, while env/config-provided target dirs are allowed through even with bad tags, so behavior changes there are high-risk for accidental deletion protection.
- Package-version qualifiers are currently ignored with warnings; tightening that behavior would affect multiple expectations here.

**Test/Build Signals**

- Success is mostly validated through exact stderr snapshots like `[REMOVED]`, `[SUMMARY]`, `[WARNING]`, and package suggestion messages.
- Filesystem assertions check that `target`, `target/debug`, `target/release`, `target/doc`, rlibs, rmeta files, and fingerprint directories are removed or preserved as intended.
- Rebuild-after-clean tests confirm whether Cargo recompiles the root package, reuses dependencies as `[FRESH]`, or leaves unaffected profiles intact.
