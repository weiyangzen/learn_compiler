# Research: sources/cargo/src/cargo/sources/registry/mod.rs

## Purpose
This is the central registry source layer. It documents Cargo’s registry model, defines the shared `RegistryData` abstraction used by local/git/sparse backends, and implements `RegistrySource`, the `Source` implementation that performs registry queries, package downloads, and unpacking.

## Important APIs/Data Structures
- `RegistrySource<'gctx>` holds the source ID, cache/extraction paths, chosen `RegistryData` backend, `RegistryIndex`, and yank-handling state.
- `RegistryConfig` models `config.json` with download URL template, optional API URL, and `auth_required`.
- `LoadResponse` and `MaybeLock` define the backend contract for index access and crate download staging.
- `RegistryData` is the core trait all registry backends implement.
- `LockMetadata` and `PACKAGE_SOURCE_LOCK` define the `.cargo-ok` unpack-completion marker format.
- Constants such as `CRATES_IO_INDEX` and `CRATES_IO_HTTP_INDEX` tie Cargo defaults to specific registry endpoints.

## Control Flow
- `RegistrySource::remote` chooses `HttpRegistry` for sparse sources and `RemoteRegistry` for git-backed sources; `local` wraps `LocalRegistry`.
- `query` applies `--precise` overrides, tries a no-update fast path for locked dependencies, then delegates actual metadata search to `RegistryIndex::query_inner`.
- Query filtering distinguishes exact/rejected/alternative/normalized searches, suppresses unsupported or invalid entries, allows whitelisted yanked packages, and warns once when a precise yanked version is selected.
- `download` asks `RegistryIndex` for the checksum, then delegates backend-specific tarball acquisition. `finish_download` validates and persists remote downloads before building the final `Package`.
- `get_pkg` unpacks the tarball, loads it via `PathSource`, and patches the manifest summary checksum from the index.
- `unpack_package` manages `.cargo-ok` compatibility across historical Cargo versions, removes suspicious or incomplete unpack directories, extracts the tarball with safety checks, and writes a JSON lock marker when successful.
- `unpack` enforces path-prefix containment, skips `.cargo-ok` inside archives, caps decompressed size to defend against zip bombs, and updates mtimes for generated files.

## Dependencies
- Depends on the registry backends (`download`, `http_remote`, `local`, `remote`) and the index manager.
- Implements the higher-level `Source` trait from `sources/source.rs`.
- Uses `PathSource` to convert unpacked source trees into `Package` values.
- Uses `GlobalContext`, `CacheLockMode`, backup/indexing helpers, and shell reporting from Cargo utilities.

## Integration Points
- Resolver-facing source operations come through this file because `RegistrySource` is the concrete `Source` implementation for registries.
- Backends only need to implement `RegistryData`; the rest of the query/download/unpack lifecycle is centralized here.
- The unpack safety rules interact with Cargo’s global package cache and with security expectations for untrusted crate archives.
- Replacement sources and source maps use `Source`-level behavior defined here.

## Risks
- The `.cargo-ok` compatibility logic is intentionally defensive; changing it can break reuse of previously unpacked sources or reopen security issues.
- Query behavior combines multiple concerns: exact matching, online/offline policy, alternative-name suggestions, and yanked handling. Small changes can affect resolver behavior nonlocally.
- `unpack` is security-sensitive because it handles untrusted tarballs and filesystem writes.
- `short_name` stability matters for cache-path continuity across Cargo versions.

## Test/Build Signals
- The file contains many user-facing warnings and compatibility notes, suggesting heavy integration-test coverage around registry downloads, yanks, offline mode, and unpack security.
- Zip-bomb limits, reserved-path handling, and `.cargo-ok` migration logic are explicit regression hotspots.
- Because this is the `Source` implementation used by registries, failures here affect both resolution and package acquisition.
