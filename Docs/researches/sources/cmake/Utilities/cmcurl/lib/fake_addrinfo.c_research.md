# Research: sources/cmake/Utilities/cmcurl/lib/fake_addrinfo.c

## Purpose
Provides a test/memdebug-oriented replacement for `getaddrinfo()` that uses c-ares and then converts the returned `ares_addrinfo` chain into a native `struct addrinfo` chain managed by curl allocators.

## Important APIs/data structures
- `r_getaddrinfo(...)`: replacement resolver entry point.
- `r_freeaddrinfo(struct addrinfo *cahead)`: frees the converted chain.
- `struct context`: callback shuttle carrying `struct ares_addrinfo *addr`.
- `async_addrinfo_cb(...)`: c-ares completion callback.
- `mk_getaddrinfo(...)`: converter from c-ares nodes to native `struct addrinfo`.

## Control flow
- `r_getaddrinfo()` initializes a c-ares channel with `ARES_OPT_EVENT_THREAD`, optionally overrides servers from `CURL_DNS_SERVER`, issues `ares_getaddrinfo`, waits synchronously for the request queue to drain, converts the result with `mk_getaddrinfo()`, frees the c-ares object, destroys the channel, and returns either `0`, `EAI_NONAME`, or an error.
- `mk_getaddrinfo()` walks c-ares nodes, filters unsupported or malformed entries, allocates each native `addrinfo` plus inline sockaddr and canonical name storage, copies fields individually for ABI safety, and links the resulting chain.
- `r_freeaddrinfo()` simply walks and frees the native chain.

## Dependencies
- Enabled only by `USE_FAKE_GETADDRINFO`, which itself depends on memdebug plus c-ares support.
- `<ares.h>` and c-ares APIs.
- Declarations in [`fake_addrinfo.h`](sources/cmake/Utilities/cmcurl/lib/fake_addrinfo.h).

## Integration points
- Intended for builds where curl wants `getaddrinfo`-like behavior under its own allocator accounting rather than the system allocator.
- Likely used by resolver abstraction layers in special test/debug configurations.

## Risks
- The implementation waits synchronously for the c-ares queue to empty, so despite using c-ares it is not asynchronous in behavior.
- Error mapping is coarse; several c-ares failures collapse to `EAI_MEMORY`.
- Only IPv4 and IPv6 families are converted; other address families are silently skipped.

## Test/build signals
- Feature gate is narrow: `CURL_MEMDEBUG`, `HAVE_GETADDRINFO`, `USE_ARES`, and `ARES_VERSION >= 1.26.0`.
- Good regression targets include conversion of mixed-family results, canonical name placement, and override server handling.
