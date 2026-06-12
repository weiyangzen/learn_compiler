# Research: sources/cargo/src/cargo/ops/vendor.rs

## Purpose
`vendor.rs` implements Cargo's vendoring workflow. It resolves all non-path dependencies across one or more workspaces, copies unpacked source trees into a vendor directory, emits `.cargo-checksum.json` metadata for each vendored crate, prunes stale vendor entries unless `no_delete` is set, and prints the `[source]` replacement configuration the user should add to `.cargo/config.toml`.

## Important APIs/data structures
- `VendorOptions<'a>` carries user-facing behavior flags: `no_delete`, `versioned_dirs`, `destination`, `extra`, and `respect_source_config`.
- `vendor(ws, opts)` is the public entry point. It expands `extra` workspaces, takes the package cache download lock, delegates to `sync`, and prints the generated config.
- `VendorConfig` and `VendorSource` are serialized into TOML. `VendorSource` has `Directory`, `Registry`, and `Git` forms that mirror Cargo `[source]` config.
- `SourceReplacementCache` wraps `SourceConfigMap` and memoizes `SourceId -> replaced SourceId` lookups so vendoring respects existing replacement config when requested.
- Helper routines:
  - `sync` orchestrates resolve, copy, checksum, cleanup, and config synthesis.
  - `cp_sources` copies filtered files and computes per-file SHA256 values.
  - `prepare_for_vendor` / `prepare_toml_for_vendor` normalize git dependency manifests so vendored `Cargo.toml` files behave more like published manifests.
  - `copy_and_checksum` streams data into the destination while hashing it.
  - `vendor_this` excludes VCS noise such as `.git`, `.gitignore`, `.gitattributes`, and `.cargo-ok`.

## Control flow
`vendor` builds a workspace list, acquires `CacheLockMode::DownloadExclusive`, and calls `sync`. `sync` canonicalizes/creates the vendor directory, computes an initial deletion set, and resolves each workspace with `ops::resolve_ws`. For each resolved package it applies source replacement, skips path dependencies, downloads package metadata, and records package IDs plus registry checksums.

It then detects duplicate package name/version pairs from different sources and errors early. For each package, it chooses a destination directory name, usually omitting the version suffix for the highest version unless `versioned_dirs` is forced. Registry packages are unpacked directly via `RegistrySource`; git and other non-registry sources are copied from an on-disk source tree discovered with `PathSource::list_files`.

During copying, `cp_sources` rewrites git `Cargo.toml` manifests through `prepare_for_vendor` so workspace-inherited settings resolve into a standalone manifest. After all files are copied or unpacked, `sync` writes `.cargo-checksum.json`, removes leftover files/directories from the old vendor tree, and constructs a `VendorConfig` that replaces each original registry or git source with a merged `vendored-sources` directory source.

## Dependencies
- Cargo core and ops: `Workspace`, `Package`, `SourceId`, `GitReference`, `ops::resolve_ws`.
- Source implementations: `SourceConfigMap`, `RegistrySource`, `PathSource`.
- Utility services: cache locking, canonicalization, shell status output, TOML/manifest conversion helpers.
- Filesystem and hashing: `cargo_util::paths`, `Sha256`, `walkdir`, `tempfile`, `serde_json`.

## Integration points
- CLI-facing vendoring command paths call `vendor`.
- The generated `VendorConfig` is intended to be pasted into `.cargo/config.toml`, so this module bridges Cargo resolution with Cargo source replacement.
- Registry unpacking depends on registry source implementations preserving pristine crate contents.
- Git vendoring relies on `PathSource` file selection and manifest normalization logic to produce a portable vendor tree.

## Risks
- Duplicate package versions from different sources are fatal; mixed-source dependency graphs can block vendoring.
- Non-registry sources are recopied every run because versions are not trusted to imply immutability.
- Manifest rewriting for git dependencies is intentionally partial; comments call it a hack for issue `#14348`, so behavior can drift from full publish-time normalization.
- `vendor_this` filters VCS files aggressively, which is usually correct but could hide intentionally relied-on files if upstream packages are unconventional.
- The unpack-then-rename path falls back to recursive copy on rename failure, which handles cross-filesystem and Windows cases but adds more I/O and edge cases.

## Test/build signals
The file contains no in-module tests. Build-time confidence instead comes from explicit error contexts, environment-variable-based test hooks such as `__CARGO_TEST_VENDOR_FALLBACK_CP_SOURCES`, and the fact that it sits on top of core Cargo resolution, registry unpack, and manifest normalization paths that are heavily exercised elsewhere.
