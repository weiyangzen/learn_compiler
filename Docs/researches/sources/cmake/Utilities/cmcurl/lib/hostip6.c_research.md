# Research: sources/cmake/Utilities/cmcurl/lib/hostip6.c

## Purpose
`hostip6.c` provides the synchronous `getaddrinfo`-based resolver backend for IPv6-capable builds. It is the modern counterpart to `hostip4.c`, handling IPv4/IPv6 family selection and numeric-host optimization in one path.

## Important APIs/data structures
- `Curl_sync_getaddrinfo(struct Curl_easy *data, uint8_t dns_queries, const char *hostname, uint16_t port, uint8_t transport)`: returns a `Curl_addrinfo` list for a host/port pair.
- Uses `struct addrinfo` hints and libcurl helpers such as `Curl_getaddrinfo_ex()` and `Curl_addrinfo_set_port()`.

## Control flow
The function starts by deriving the requested family from `dns_queries`: AAAA-only requests use `PF_UNSPEC`, while the default is `PF_INET`. It then fills `addrinfo` hints, selecting `SOCK_STREAM` for TCP and `SOCK_DGRAM` otherwise.

When `USE_RESOLVE_ON_IPS` is not defined, the function probes whether the hostname is already a numeric IPv4 or IPv6 literal. If so, it sets `AI_NUMERICHOST` to avoid reverse-lookup behavior, except on Apple platforms where the comment notes synthesized IPv6 behavior can depend on leaving that flag clear for some cases.

After formatting the port string when present, it calls `Curl_getaddrinfo_ex()`. Failure logs an informational message and returns `NULL`; success optionally normalizes the returned port in the address list and returns it to the caller.

## Dependencies
- IPv6-capable networking headers and address parsing helpers.
- `curl_addrinfo.h`, `hostip.h`, and `connect.h` for shared types and transport constants.
- `curlx/inet_pton.h` for numeric-host detection.

## Integration points
- Used indirectly from `hostip.c` in `CURLRES_SYNCH` IPv6-enabled builds.
- Honors higher-level DNS query selection (`A` vs `AAAA`) and transport selection from callers.
- Produces the same `Curl_addrinfo` abstraction consumed by the DNS cache and connection setup paths.

## Risks
- Family selection is intentionally coarse: AAAA requests allow `PF_UNSPEC`, so caller expectations about address ordering depend on the platform `getaddrinfo` implementation.
- Numeric-host optimization has platform-specific exceptions noted in comments, which means behavior can differ subtly across operating systems.
- On failure the function only logs and returns `NULL`; distinguishing transient resolver errors from hard failures is left to upper layers.

## Test/build signals
- Entire file is gated by `CURLRES_IPV6`, and the synchronous entry point only exists with `CURLRES_SYNCH`.
- `USE_RESOLVE_ON_IPS` changes whether numeric addresses bypass name service logic.
- The function's logging on failure is a simple observable signal for resolver integration tests.
