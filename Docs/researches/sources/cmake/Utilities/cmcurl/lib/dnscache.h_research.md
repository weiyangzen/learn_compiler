# Research: sources/cmake/Utilities/cmcurl/lib/dnscache.h

## Purpose
Declares the DNS cache data structures and public internal APIs for creating, storing, retrieving, linking, pruning, and preloading cached name-resolution entries.

## Important APIs/data structures
- `struct Curl_dns_entry`: flexible cache entry holding address list, optional HTTPS RR info, timestamp, refcount, port, query/response bitmasks, and copied hostname.
- `struct Curl_dnscache`: wrapper around a `Curl_hash`.
- APIs for entry creation, linking/unlinking, cache init/destroy/prune/clear, lookup, add, negative add, HTTPS RR attachment, and `Curl_loadhostpairs`.

## Control flow
- No executable logic in the header, but comments define ownership rules:
- `Curl_dnscache_mk_entry*()` return refcount-1 entries and take ownership of supplied address lists.
- `Curl_dnscache_get()` returns borrowed cache entries that must be released with `Curl_dns_entry_unlink()`.
- `Curl_dnscache_add()` increments refcount on success.

## Dependencies
- `hash.h`, `curlx/timeval.h`, and forward declarations for resolver-related structs.
- Optional `USE_HTTPSRR` fields and API.
- Implementation in [`dnscache.c`](sources/cmake/Utilities/cmcurl/lib/dnscache.c).

## Integration points
- Included by resolver code, DoH handling, and connection setup that needs cached results.
- Encodes the ownership contract shared across the resolver subsystem.

## Risks
- Flexible-array-style `hostname[1]` means allocation sizing must stay consistent with the implementation.
- Misunderstanding the reference-count contract is the main maintenance hazard.

## Test/build signals
- Header comments are precise enough to drive unit tests for ownership and lifecycle.
- Feature gates alter layout when `USE_HTTPSRR` is enabled.
