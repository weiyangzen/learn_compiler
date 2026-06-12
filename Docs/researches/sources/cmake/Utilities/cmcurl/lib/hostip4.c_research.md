# Research: sources/cmake/Utilities/cmcurl/lib/hostip4.c

## Purpose
`hostip4.c` provides IPv4-oriented resolver backends for builds that do not use the IPv6 `getaddrinfo` path. It supplies the synchronous `Curl_sync_getaddrinfo()` wrapper for plain IPv4 builds and the thread-safe `Curl_ipv4_resolve_r()` helper used by both synchronous and asynchronous resolver configurations.

## Important APIs/data structures
- `Curl_sync_getaddrinfo(...)`: in `CURLRES_SYNCH` + `CURLRES_IPV4` builds, delegates to the IPv4 thread-safe helper.
- `Curl_ipv4_resolve_r(const char *hostname, uint16_t port)`: returns a `Curl_addrinfo` chain for an IPv4 host/port pair.
- Uses `struct Curl_addrinfo`, `struct hostent`, `struct addrinfo`, and `Curl_he2ai()` conversion.

## Control flow
The synchronous entry point is intentionally thin: it ignores `dns_queries` and `transport`, calls `Curl_ipv4_resolve_r()`, and logs a failure through `infof()` when no address is returned.

`Curl_ipv4_resolve_r()` is the real implementation. It selects one of several platform branches at compile time:
- Preferred path: `getaddrinfo()` when both available and documented as thread-safe.
- Otherwise, one of the three `gethostbyname_r()` variants (`_5`, `_6`, `_3`) depending on platform ABI.
- Final fallback: plain `gethostbyname()` on platforms where that is the only or preferred option.

For the reentrant `gethostbyname_r()` branches, the file allocates a fixed-size `CURL_HOSTENT_SIZE` buffer, performs the resolver call with platform-specific signatures, and frees the buffer after converting the resulting `hostent` to `Curl_addrinfo`. The comments document several historical platform quirks, especially glibc and AIX behavior.

## Dependencies
- Platform networking headers for IPv4 resolution.
- `curl_addrinfo.h` for libcurl's internal address representation.
- `hostip.h` for resolver declarations and `CURL_HOSTENT_SIZE`.
- `url.h` and `urldata.h` for logging and shared types.

## Integration points
- Called from `hostip.c` when synchronous or async resolution needs a thread-safe IPv4-only resolver backend.
- Bridges legacy `hostent` APIs into libcurl's uniform `Curl_addrinfo` representation.
- Serves as the non-ares/non-Amiga IPv4 backend.

## Risks
- Behavior is platform-fragmented and relies on compile-time detection of the correct `gethostbyname_r()` signature.
- The fixed hostent buffer is a compatibility compromise; some branches knowingly over-allocate to avoid deeper copy/reallocation logic.
- The plain `gethostbyname()` fallback is not thread-safe in a general sense, so correctness depends on platform-specific guarantees or build choices.

## Test/build signals
- File is only active in `CURLRES_IPV4` builds; `Curl_sync_getaddrinfo()` is present only with `CURLRES_SYNCH`.
- Additional exclusions (`!USE_RESOLV_ARES`, `!CURLRES_AMIGA`) select whether `Curl_ipv4_resolve_r()` is compiled here.
- The extensive platform comments and conditional branches are strong signals that cross-platform resolver tests matter more than logic-unit tests alone.
