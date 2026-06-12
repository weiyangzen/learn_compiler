# Research: sources/cargo/src/cargo/sources/registry/local.rs

## Purpose
This file implements a filesystem-backed registry where both the index and crate tarballs already exist locally. It adapts that layout to Cargo’s `RegistryData` interface, including checksum verification for `.crate` files before unpacking.

## Important APIs/Data Structures
- `LocalRegistry<'gctx>` stores the index root, registry root, extraction destination, `GlobalContext`, an `updated` flag, and a `quiet` flag.
- It implements `RegistryData` with local filesystem semantics rather than network fetching.
- `download` returns `MaybeLock::Ready(File)` because local registries never request network downloads.

## Control Flow
- `new` points `src_path` into Cargo’s shared registry source cache while leaving the index and `.crate` files under the provided local registry root.
- `update` is a one-time existence check that validates the registry root and `index/` subdirectory are both directories.
- `load` lazily runs `update`, reads the requested index file bytes from disk, and maps a missing file to `LoadResponse::NotFound`.
- `config` always returns `None` because local registries do not expose remote API/download configuration.
- `download` opens the already-present `.crate` file, skips checksum validation if the unpacked source directory already exists, otherwise verifies SHA-256 and rewinds the file for unpacking.
- `finish_download` panics because this backend should never enter the remote-download completion path.

## Dependencies
- Depends on registry-layer `LoadResponse`, `MaybeLock`, `RegistryConfig`, and `RegistryData`.
- Uses `Sha256` for tarball integrity verification and `cargo_util::paths` for reading/opening files.
- Uses `Filesystem` and `GlobalContext` for cache path construction and user-visible unpack status.

## Integration Points
- `RegistrySource::local` constructs this backend for path-based local registries.
- `RegistryIndex` queries it through `load`, using the same index parsing path as remote registries.
- `RegistrySource::get_pkg` later unpacks verified tarballs into Cargo’s shared registry source cache.

## Risks
- Locking is intentionally externalized; `assert_index_locked` uses unlocked filesystem access, so callers must coordinate concurrent mutation themselves.
- Skipping checksum verification when extracted sources already exist assumes the existing source cache is trustworthy.
- `finish_download` is a hard panic if an unexpected higher-level path reaches it.

## Test/Build Signals
- The backend is simple and likely covered mainly by integration tests for local registry resolution and unpacking.
- Error messages around bad directory layout and checksum mismatches are strong user-facing signals.
- Since it shares the same `RegistryIndex` parsing stack as remote registries, many metadata parsing tests exercise this backend indirectly.
