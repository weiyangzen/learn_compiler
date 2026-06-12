# Research: sources/cargo/src/cargo/sources/registry/index/cache.rs

## Purpose
This file defines Cargo’s on-disk summary cache for registry index entries. Its goal is to avoid reparsing full JSON index lines on every build by storing a compact cache keyed by crate name that records semver versions alongside raw JSON blobs.

## Important APIs/Data Structures
- `SummariesCache<'a>` stores `versions: Vec<(Version, &'a [u8])>` and an `index_version` string used for invalidation.
- `CURRENT_CACHE_VERSION` gates compatibility of the cache format across Cargo versions.
- `CacheManager<'gctx>` manages cache file lookup, writes, invalidation, and one-time warning emission.
- Cache format fields include cache version, index schema version (`INDEX_V_MAX`), index file version, and repeated `(version, json)` pairs.

## Control Flow
- `SummariesCache::parse` validates the cache header, ensures the cache version and schema version match the current Cargo build, then splits the payload on NUL bytes to reconstruct the index version and per-version blobs.
- `serialize` writes the inverse layout, preserving the order and raw JSON blobs needed for later lazy parsing.
- `CacheManager::get` maps crate names through `make_dep_path` into the `.cache` directory and reads bytes if present.
- `put` delegates to `put_inner`, which creates parent directories, asserts the global download lock, writes the cache file, and emits a shell warning only once if writes fail.
- `invalidate` best-effort removes a stale cache file and ignores missing-file cases.

## Dependencies
- Depends on `semver::Version`, `make_dep_path`, `Filesystem`, and `GlobalContext`.
- Uses `CacheLockMode::DownloadExclusive` to ensure cache writes are protected by the global package cache lock.
- Relies on `INDEX_V_MAX` and the `split` helper from `registry/index/mod.rs`.

## Integration Points
- `RegistryIndex::Summaries::parse` reads from `CacheManager` before consulting the underlying `RegistryData`.
- `Summaries::parse_cache` relies on `SummariesCache::parse` preserving raw-slice provenance into the original byte buffer.
- Any schema or parsing change in `IndexSummary::parse` must coordinate with `CURRENT_CACHE_VERSION` and `INDEX_V_MAX`.

## Risks
- The format intentionally stores borrowed slices into a shared byte buffer; corruption in offset math would break lazy parsing later.
- Version mismatches cause hard cache rejection, which is safe but can cause broad cache rebuilds.
- Cache writes are best-effort; persistent write failures degrade performance rather than correctness.
- The format uses NUL delimiters and assumes package metadata never requires escaping within the cache representation.

## Test/Build Signals
- The file includes debug-assertion roundtrip checks in callers, signaling cache serialization/deserialization correctness is expected to be validated in debug/test builds.
- Warnings about multiple Cargo versions and semver metadata handling indicate regression tests likely exist around cache invalidation and duplicate semantic versions.
- Build impact is high: failures here mostly manifest as performance regressions or unexpected index reloads rather than immediate functional breakage.
