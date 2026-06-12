# Research: sources/cmake/Utilities/cmcurl/lib/curl_share.c

## Purpose
- Implements libcurl shared-handle lifecycle and option management for shared DNS cache, cookies, HSTS, SSL session cache, PSL state, and connection pooling.

## Important APIs/Data Structures
- Main object is `struct Curl_share` from `curl_share.h`, especially `specifier`, `ref_count`, `lockfunc`, `unlockfunc`, shared caches, and `admin`.
- Public entry points here are `curl_share_init`, `curl_share_setopt`, `curl_share_cleanup`, `Curl_share_lock`, `Curl_share_unlock`, `Curl_share_easy_link`, and `Curl_share_easy_unlink`.
- Internal helpers include `share_destroy`, `share_ref_inc/dec`, `share_lock_acquire/release`, `share_in_use`, and `share_unlink`.

## Control Flow
- `curl_share_init` allocates and initializes the share object, creates an internal admin easy handle, sets default share bits, and initializes mutex/DNS state.
- `curl_share_setopt` first rejects active shares, then applies `SHARE` or `UNSHARE` requests by lazily creating or destroying the requested shared subsystem.
- Easy-handle association goes through `Curl_share_easy_link` and `Curl_share_easy_unlink`, which update refcounts, attach/detach shared state from the easy handle, and tear down the share when the last reference disappears.

## Dependencies
- Depends on `urldata.h`, `multiif.h`, `curl_threads.h`, `curl_share.h`, `vtls/vtls.h`, `vtls/vtls_scache.h`, `hsts.h`, and `url.h`.
- Uses subsystem-specific helpers such as `Curl_dnscache_*`, `Curl_cookie_*`, `Curl_hsts_*`, `Curl_ssl_scache_*`, `Curl_cpool_*`, and `Curl_detach_connection`.

## Integration Points
- Bridges easy handles to shared caches and connection pools used elsewhere in the transfer engine.
- Lock/unlock callbacks are application-provided but invoked from this internal machinery when shared data types are accessed.

## Risks
- Refcount correctness is central; a missed increment/decrement would leak or prematurely free a share object.
- Behavior differs depending on `USE_MUTEX`; without native mutexes, the code leans more on user lock callbacks and a volatile `has_been_shared` marker.
- `curl_share_setopt` disallows mutation while in use, so callers that race option changes against active users can fail with `CURLSHE_IN_USE`.

## Test/Build Signals
- The code has strong `DEBUGASSERT` coverage around refcounts and callbacks.
- Build behavior changes with `USE_SSL`, cookie/HSTS toggles, PSL support, and connection sharing, so matrix coverage across those features matters.

