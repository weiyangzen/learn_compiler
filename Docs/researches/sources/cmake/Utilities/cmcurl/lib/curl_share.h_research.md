# Research: sources/cmake/Utilities/cmcurl/lib/curl_share.h

## Purpose
- Declares the private shared-handle structure and the internal link/lock helpers used by libcurl when multiple easy handles share state.

## Important APIs/Data Structures
- `struct Curl_share` contains handle identity (`magic`), enabled share types (`specifier`), lifecycle state (`ref_count`, `has_been_shared`), app callbacks, and owned shared subsystems such as `cpool`, `dnscache`, cookies, PSL cache, HSTS, and SSL session cache.
- Declares `Curl_share_lock`, `Curl_share_unlock`, `Curl_share_easy_link`, and `Curl_share_easy_unlink`.
- Provides convenience macros like `GOOD_SHARE_HANDLE`, `CURL_SHARE_KEEP_CONNECT`, and `CURL_SHARE_ssl_scache`.

## Control Flow
- This header expresses state layout rather than runtime behavior.
- The meaningful control decisions encoded here are bitfield-style `specifier` checks via the macros, which gate whether a given easy handle should consult a shared subsystem.

## Dependencies
- Includes `curl_setup.h`, `curl_threads.h`, `cookie.h`, `psl.h`, `urldata.h`, and `conncache.h`.
- Forward-declares `struct Curl_easy` and `struct Curl_ssl_scache`.

## Integration Points
- Consumed by `curl_share.c` for lifecycle logic and by other libcurl modules that need to test whether a handle uses shared connection or SSL session state.
- The embedded caches make this struct a convergence point between DNS, cookie, HSTS, PSL, SSL, and connection-management subsystems.

## Risks
- Layout changes are high impact because many internal modules depend on the exact embedded members and share-type bits.
- The mutex fields only exist under `USE_MUTEX`, so code touching synchronization must respect compile-time layout differences.

## Test/Build Signals
- Build signal is primarily successful compilation across feature combinations that add/remove members (`USE_SSL`, `USE_LIBPSL`, cookies, HSTS, mutexes).
- No local runtime tests are defined in the header.

