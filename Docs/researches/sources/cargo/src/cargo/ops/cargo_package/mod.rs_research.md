# Research: sources/cargo/src/cargo/ops/cargo_package/mod.rs

## Purpose
Implements `cargo package`: file selection, manifest normalization, lockfile generation, archive creation, local-registry overlay setup for inter-package workspace dependencies, metadata checks, yanked-package warnings, and optional verification of the resulting `.crate`.

## Important APIs/Data Structures
- `PackageMessageFormat` selects human vs JSON output for `--list`.
- `PackageOpts` is the main execution config, including verification, lockfile, registry, target, and dry-run behavior.
- `ArchiveFile`, `FileContents`, and `GeneratedFile` describe files copied into the archive or synthesized on the fly.
- `LocalDependencies<T>` models dependency edges among only the packages being packaged.
- `TmpRegistry` is a temporary local index/tarball overlay used to resolve workspace-local dependencies during lockfile generation and verification.
- Key helpers: `package`, `package_with_dep_graph`, `do_package`, `prepare_archive`, `build_ar_list`, `build_lock`, `tar`, `compare_resolve`, `check_yanked`.

## Control Flow
`package` resolves the package selection, filters workspace members, delegates to `do_package`, then copies finished tarballs into the target `package` directory. `do_package` optionally validates an existing lockfile, computes dependency ordering between selected local packages, constructs a `TmpRegistry` when lockfile/verify flows need one, prepares each archive, either prints `--list` output or creates tarballs, adds created packages to the local overlay, and finally runs `verify::run_verify` on each output when enabled.

`prepare_archive` loads a `PathSource`, checks metadata, gathers source files, consults VCS state, and passes the file list to `build_ar_list`. `build_ar_list` normalizes file inclusion, reserves `Cargo.toml.orig` and `.cargo_vcs_info.json`, synthesizes generated `Cargo.toml` and optional `Cargo.lock`, validates manifest-declared extra files such as `readme` and `license-file`, and rejects invalid custom build paths. `tar` then emits deterministic archive entries, generating manifest/lock/VCS JSON content in memory. `build_lock` spins up an ephemeral workspace, overlays any temporary registry, resolves dependencies, compares old vs new lock contents, warns on yanked entries, and serializes the lockfile text.

## Dependencies
- Cargo resolution and registry ops: `resolve_ws`, `resolve_with_previous`, `write_pkg_lockfile`, `prepare_for_publish`, registry helpers, and `get_resolved_packages`.
- Source/model types: `Workspace`, `Package`, `PackageId`, `Target`, `PathSource`, `PathEntry`.
- Archive/compression stack: `tar`, `flate2`, `FileLock`, filesystem utilities.
- Reporting and message schemas: shell status output and `cargo_util_schemas::messages::PackageList`.
- Submodules `vcs` and `verify` own repository cleanliness checks and post-build verification.

## Integration Points
- Produces `.crate` archives under `target/package`.
- Rewrites manifests to publish-normalized contents and optionally injects a generated `Cargo.lock`.
- Uses a temporary registry overlay so workspace packages can depend on each other as if already published.
- Emits JSON or line-oriented file listings for `--list`, which downstream tooling can consume.

## Risks
- Packaging correctness depends on subtle file-selection rules: reserved names, case-insensitive collisions, external readme/license paths, and custom build script locations.
- Lockfile generation for dry-run publishing mutates checksum behavior through overlay state, which is easy to miss when debugging differences from normal packaging.
- The local dependency graph intentionally ignores version matching and cycles because it assumes path dependencies inside the same workspace.
- Deterministic archive behavior relies on generated timestamps and normalized metadata; regressions here would affect reproducibility.

## Test/Build Signals
Build-time signals include explicit dependency version validation, optional metadata warnings, lockfile regeneration, yanked-package checks, tarball creation, and optional compile-based verification through `verify::run_verify`. Verbose mode additionally reports lockfile drift via `compare_resolve`, which helps diagnose package-time dependency changes.
