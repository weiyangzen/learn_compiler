# Research: sources/cargo/src/cargo/sources/registry/index/mod.rs

## Purpose
This module is Cargo’s registry index manager. It sits above `RegistryData` backends and below `RegistrySource`, handling crate metadata lookup, lazy parsing of index entries, in-memory deduplication of concurrent queries, offline behavior, and integration with the on-disk summary cache.

## Important APIs/Data Structures
- `RegistryIndex<'gctx>` owns the source ID, index path, in-memory summaries cache, in-flight query deduplication map, `GlobalContext`, and `CacheManager`.
- `Summaries` stores `raw_data` plus `versions: Vec<(Version, RefCell<MaybeIndexSummary>)>` for lazy parse-on-demand behavior.
- `MaybeIndexSummary` is either `Unparsed { start, end }` into `raw_data` or a fully `Parsed(IndexSummary)`.
- `IndexSummary` classifies entries as `Candidate`, `Yanked`, `Offline`, `Unsupported`, or `Invalid`.
- `registry_dependency_into_dep` converts schema-level `RegistryDependency` data into Cargo `Dependency` values.

## Control Flow
- `RegistryIndex::summaries` first resolves a shared `Summaries` object with `load_summaries`, then iterates only matching versions and lazily parses just those rows that satisfy the requested version requirement.
- `load_summaries` first checks the in-memory map, then coalesces concurrent same-crate requests with a `oneshot` waiter list so only one backend load runs.
- `load_summaries_uncached` calls `RegistryData::prepare`, asserts the index lock, and delegates to `Summaries::parse`.
- `Summaries::parse` attempts the fast path through `CacheManager::get` and `parse_cache`; then it asks the backend `load` method whether the cache is valid, absent, or stale.
- On fresh data, `Summaries::parse` scans every newline-delimited JSON record, parses `IndexSummary`, stores the raw line in the serialized cache, and stores the parsed or recoverable summary in memory.
- `query_inner` implements Cargo’s offline semantics: first try local-only results when offline, then retry with online semantics if needed so optional or unused dependencies can still resolve.
- `IndexSummary::parse` has a careful recovery path: if full JSON parsing fails, it tries to recover minimal name/version/rust-version/schema information so the package can still participate as `Invalid` or `Unsupported` instead of disappearing entirely.

## Dependencies
- Depends on `RegistryData` and `LoadResponse` from the registry module.
- Uses `cargo_util_schemas::index::IndexPackage` and `RegistryDependency` as the wire format.
- Uses `CacheManager`/`SummariesCache` from the local cache layer.
- Depends on Cargo core types such as `Summary`, `Dependency`, `PackageId`, `SourceId`, `CliUnstable`, and `OptVersionReq`.

## Integration Points
- `RegistrySource` delegates all metadata queries, checksum lookups, and yank checks to this module.
- Backend implementations in `local.rs`, `remote.rs`, and `http_remote.rs` must honor `load` and `index_version` contracts used here.
- Resolver performance depends directly on lazy parsing and concurrent request coalescing in this module.
- Schema-version behavior ties directly to the index cache versioning logic in `index/cache.rs`.

## Risks
- The recovery logic in `IndexSummary::parse` is intentionally conservative; incorrect errors here can poison caches or hide versions across Cargo versions.
- `Summaries::parse` rebuilds cache files from raw index lines, so backend inconsistencies in `index_version` handling can lead to unnecessary reparsing.
- Offline classification depends on `RegistryData::is_crate_downloaded`; if a backend lies, resolution can incorrectly treat available packages as unavailable or vice versa.
- The concurrency deduplication only publishes successful loads to waiters; persistent failures can repeatedly retrigger expensive backend loads.

## Test/Build Signals
- The comments emphasize null-build performance, so benchmark and regression sensitivity is high even when functional behavior is unchanged.
- Distinct branches for `CacheValid`, `NotFound`, `Data`, recovery parsing, unsupported schema versions, and offline behavior imply broad unit/integration coverage is needed.
- Compile-time coupling is wide: schema changes, resolver changes, and backend `RegistryData` changes all propagate here quickly.
