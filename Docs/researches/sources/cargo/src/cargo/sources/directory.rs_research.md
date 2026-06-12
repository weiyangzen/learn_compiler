# Research: sources/cargo/src/cargo/sources/directory.rs

## Purpose
`directory.rs` implements `DirectorySource`, Cargo's source type for pre-unpacked vendored crates. It models a vendor directory produced by `cargo vendor`, loading crate manifests from child directories and verifying file integrity with `.cargo-checksum.json`.

## Important APIs/data structures
- `DirectorySource<'gctx>` holds the `SourceId`, root directory, loaded package map, `GlobalContext`, and an `updated` flag.
- `Checksum` matches `.cargo-checksum.json` with:
  - `package`: optional checksum of the original `.crate` archive.
  - `files`: per-file SHA256 map for source verification.
- `new(path, id, gctx)` constructs an unloaded source.
- `update()` scans the vendor root and populates `packages`.
- `Source` trait methods implement query, download, fingerprint, and verification behavior.

## Control flow
The source lazily populates itself on first query/download. `update` clears any previously loaded package map, reads one directory level under the root, skips dot-directories, and ignores entries without a `Cargo.toml`. For each candidate directory it builds a `PathSource`, loads the root package, reads `.cargo-checksum.json`, deserializes it, and if a package checksum exists injects it into the package summary before storing `(Package, Checksum)` by `PackageId`.

As a `Source`, `query` filters loaded packages by dependency match semantics and emits `IndexSummary::Candidate` values. `download` returns `MaybePackage::Ready` because there is no network fetch. `verify` recomputes SHA256 for every listed file and fails if any checksum diverges, explicitly steering users toward `[patch]` instead of in-place edits to vendored sources.

## Dependencies
- Local source loading via `PathSource`.
- Core package identifiers and summaries: `Dependency`, `Package`, `PackageId`, `SourceId`, `IndexSummary`.
- Filesystem/hashing utilities: `cargo_util::paths`, `Sha256`, `serde_json`.
- Diagnostics and context: `anyhow`, `GlobalContext`.

## Integration points
- `cargo vendor` produces the directory format this source expects.
- `SourceConfigMap` can instantiate directory sources through `[source] directory = ...`.
- Checksum support and `requires_precise = true` make it suitable as a replacement for immutable sources once lockfile state exists.

## Risks
- A malformed or missing `.cargo-checksum.json` in any package aborts source loading for that package scan path.
- Only one directory level is scanned; nested vendor layouts are not discovered.
- Missing `Cargo.toml` directories are silently skipped, which is convenient for mixed-content vendor trees but can mask incomplete vendoring.
- Verification only checks files listed in the checksum manifest, so correctness depends on the vendor-generation step having produced a complete listing.

## Test/build signals
No in-file tests are present. Confidence comes from strict runtime verification behavior, strong error contexts around checksum parsing and hashing, and its narrow contract with `cargo vendor`.
