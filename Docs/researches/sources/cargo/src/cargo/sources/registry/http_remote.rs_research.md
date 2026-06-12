# Research: sources/cargo/src/cargo/sources/registry/http_remote.rs

## Purpose
This file implements the sparse HTTP registry backend used by Cargo for remote registries. `HttpRegistry` satisfies the `RegistryData` trait by fetching `config.json` and per-crate index entries over HTTP, caching both index metadata and downloaded `.crate` tarballs on disk, and tracking freshness so repeated queries avoid unnecessary network requests.

## Important APIs/Data Structures
- `HttpRegistry<'gctx>` wraps a cached `RegistryConfig` and an `HttpBackend`.
- `HttpBackend<'gctx>` owns index/cache filesystem roots, the sparse index base URL, freshness tracking, progress state, auth state, and request accounting.
- `RegistryData` methods implemented here: `prepare`, `load`, `config`, `invalidate_cache`, `download`, `finish_download`, and `is_crate_downloaded`.
- `LoadResponse` is used to distinguish `CacheValid`, fresh `Data`, and `NotFound`.
- HTTP version tracking uses `ETag` or `Last-Modified` headers encoded into the `index_version` string.

## Control Flow
- `HttpRegistry::config_opt` memoizes `config.json`, but only reuses it when `HttpBackend::is_fresh("config.json")` says the cache is still valid.
- `config_opt_inner` first tries an on-disk cached `config.json`, primes `auth_required` from that cached file, then fetches the remote config. A first unauthenticated `401` triggers a retry with authorization enabled.
- `load` ensures config is loaded, propagates `auth_required`, converts the package path to UTF-8, and delegates to `sparse_fetch`.
- `sparse_fetch` uses freshness rules plus the caller’s cached `index_version` to decide whether to return `CacheValid`, probe with conditional headers, or fetch unconditionally.
- `HttpBackend::fetch_uncached` wraps `fetch_uncached_no_retry` in Cargo’s retry policy, updates in-flight counters, and marks the path fresh after completion.
- `fetch_uncached_no_retry` builds the GET request, attaches protocol and auth headers, decodes response status, captures auth challenge headers, and turns `200/304/404/401` into `LoadResponse` or rich errors.
- `download` and `finish_download` delegate crate tarball handling to `registry::download`, using registry config to construct download URLs.

## Dependencies
- Depends on `RegistryData`, `RegistryConfig`, `LoadResponse`, and `download` from the registry module.
- Uses `auth::auth_token` and `AuthorizationError` for authenticated sparse registries.
- Uses `GlobalContext` for HTTP clients, shell output, locks, and network policy.
- Uses `Retry` for backoff and `Progress` for sparse index status updates.
- Uses `CacheLockMode::DownloadExclusive` to assert cache/index access is synchronized.

## Integration Points
- `RegistrySource::remote` selects this backend for `SourceId::is_sparse()`.
- `RegistryIndex` calls `load` repeatedly for per-crate index files and expects stable `LoadResponse` semantics for cache reuse.
- `registry::download` consumes `RegistryConfig::dl` and the cache root exposed here.
- Auth failures feed Cargo’s credential-provider pipeline through `util::auth`.

## Risks
- Freshness tracking is process-local; `requested_update` and `fresh` state must stay coherent with caller expectations or stale index entries can persist.
- `config.json` is cached outside the index cache format and has separate invalidation behavior; mismatches here can cause confusing auth behavior.
- Auth handling depends on parsing `WWW-Authenticate: Cargo ...` challenges correctly; nonstandard servers may degrade diagnostics.
- `assert_index_locked` panics if higher-level code forgets the download lock.
- Unknown `index_version` formats are logged and ignored, which can increase network traffic.

## Test/Build Signals
- The file contains explicit offline and `no_index_update` paths, indicating tests likely cover cache-only sparse resolution.
- Retry, conditional request, and auth-retry branches are distinct enough that integration tests around sparse registries and authenticated registries are important.
- Compile-time signal: this module is async and tied to `RegistryData`; breakage here would surface broadly in remote registry resolution and downloads.
