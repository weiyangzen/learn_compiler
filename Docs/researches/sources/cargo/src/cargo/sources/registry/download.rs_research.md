# Research: sources/cargo/src/cargo/sources/registry/download.rs

## Purpose
`registry/download.rs` provides shared crate-download cache logic for registry implementations. It decides whether a crate tarball is already present, constructs download URLs and auth metadata when it is not, verifies downloaded bytes against the expected checksum, and persists the result into Cargo's package cache.

## Important APIs/data structures
- `download(...) -> CargoResult<MaybeLock>` checks the cache and either returns a ready file handle or a `MaybeLock::Download` descriptor containing URL, package descriptor, and optional authorization token.
- `finish_download(...) -> CargoResult<File>` verifies the downloaded bytes, records cache usage, writes the tarball into the cache if needed, and returns a seeked file handle.
- `is_crate_downloaded(...) -> bool` is a lightweight cache-presence check.
- URL template placeholders:
  - `{crate}`
  - `{version}`
  - `{prefix}`
  - `{lowerprefix}`
  - `{sha256-checksum}`

## Control flow
`download` first computes the expected tarball path under the registry cache and asserts that Cargo holds the download-exclusive package cache lock. It tries a read-only open path first so callers can reuse an existing tarball without taking a write lock or depending on a writable filesystem. A non-empty existing file is treated as ready and its use is recorded in global cache tracking.

If the tarball is absent or empty, `download` expands the registry download URL. When the configured URL contains no placeholders, it falls back to Cargo's historic `/{crate}/{version}/download` suffix behavior. If the registry requires auth, it acquires a read token via `auth::auth_token`. It then returns `MaybeLock::Download` so a higher layer can perform the actual network transfer.

`finish_download` recomputes the SHA256 of the received bytes, fails on mismatch, records cache usage, creates the cache directory if needed, opens/creates the destination file under the locked cache path, and writes the bytes only if the file was still empty. That preserves correctness under concurrent or retried download flows that may already have completed the write.

## Dependencies
- Registry metadata types: `RegistryConfig`, `MaybeLock`.
- Core package identity: `PackageId`.
- Cache tracking and lock enforcement via `GlobalContext` and `CacheLockMode`.
- Auth token retrieval via `crate::util::auth`.
- SHA256 hashing and registry path-prefix generation via `cargo_util`.

## Integration points
- Used by both HTTP and remote registry implementations as the shared crate-tarball cache layer.
- Depends on higher-level registry code to provide the expected checksum and to perform the network download when `MaybeLock::Download` is returned.
- Contributes to Cargo's global cache-usage tracking for cleanup/accounting.

## Risks
- Correctness depends on the checksum supplied by registry metadata; a wrong checksum blocks installs, but that is preferable to accepting corrupt bytes.
- The historic URL fallback is only used when no template markers are present, so registry config shape materially changes URL construction.
- Empty files are treated as interrupted downloads and retried, which is sensible but assumes zero-length is always invalid.

## Test/build signals
This file has no local tests. Its logic is compact, heavily context-annotated, and guarded by checksum verification plus cache-lock assertions, which provide strong runtime safety signals despite the lack of unit coverage.
