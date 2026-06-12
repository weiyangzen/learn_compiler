# Research: sources/cmake/Utilities/cmcurl/lib/psl.c

## Purpose
`psl.c` manages shared Public Suffix List access when libcurl is built with libpsl. It provides cached acquisition, refresh, release, and destruction of PSL contexts under libcurl share-locking rules.

## Important APIs/Data Structures
- `struct PslCache` is declared in the header and stores the active `psl_ctx_t *`, expiry time, and whether the context is dynamically allocated.
- `Curl_psl_use` acquires or refreshes the cached PSL and returns it with a shared lock still held.
- `Curl_psl_release` releases that share lock.
- `Curl_psl_destroy` frees a dynamic PSL and resets the cache entry.

## Control Flow
- `Curl_psl_use` first takes a shared share-lock on `CURL_LOCK_DATA_PSL`.
- If the cache is missing or expired, it intentionally drops the shared lock, takes an exclusive lock, rechecks the cache, and then attempts to load `psl_latest` when available or fall back to `psl_builtin`.
- On successful refresh it updates `psl`, `dynamic`, and `expires`, releases the exclusive lock, and reacquires a shared lock before returning.
- If no PSL is available, it unlocks before returning `NULL`.
- `Curl_psl_release` is the symmetric unlock function for successful `Curl_psl_use` calls.

## Dependencies
- `libpsl` APIs such as `psl_latest`, `psl_builtin`, and `psl_free`.
- libcurl share locking via `curl_share.h`.
- Current time comes from `Curl_pgrs_now`, so this tiny cache helper depends on the progress/time subsystem.

## Integration Points
- Cookie and domain-matching logic elsewhere can call `Curl_psl_use` to obtain a consistent PSL view under share synchronization.
- Cache lifetime is centralized here, so consumers do not need to know whether the active PSL came from a dynamic refresh or built-in data.

## Risks
- Locking discipline is subtle because `Curl_psl_use` returns while still holding a shared lock; callers must always pair it with `Curl_psl_release`.
- Expiry and refresh logic are time-based and multithread-sensitive; incorrect lock handling would deadlock or race refreshes.
- The fallback to built-in data means result freshness depends on libpsl capabilities and runtime availability.

## Test/Build Signals
- Entire file is gated by `USE_LIBPSL`.
- Version-dependent behavior is guarded by `PSL_VERSION_NUMBER >= 0x001000`.
- No unit hooks are present; correctness is mainly visible through cookie-domain behavior and thread-safe shared-cache usage.
