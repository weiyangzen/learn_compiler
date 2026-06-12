# Research: sources/cmake/Utilities/cmcurl/lib/hostip.h

## Purpose
`hostip.h` is the internal resolver interface for libcurl. It defines DNS query flags, timeout defaults, ALPN-related enums for HTTPS RR/Alt-Svc interactions, and the public-to-internal resolver API used by connection setup code and async resolver backends.

## Important APIs/data structures
- DNS query flag set:
  - `CURL_DNSQ_A`
  - `CURL_DNSQ_AAAA`
  - `CURL_DNSQ_HTTPS`
  - helpers `CURL_DNSQ_ALL` and `CURL_DNSQ_IP(x)`
- Constants:
  - `CURL_HOSTENT_SIZE`
  - `CURL_TIMEOUT_RESOLVE_MS`
- `enum alpnid`: maps HTTP protocol identifiers to Alt-Svc constants (`ALPN_h1`, `ALPN_h2`, `ALPN_h3`).
- Core APIs:
  - `Curl_resolv_dns_queries`
  - `Curl_host_is_ipnum`
  - `Curl_probeipv6`
  - `Curl_ipv4_resolve_r`
  - `Curl_printable_address`
  - `Curl_resolv`
  - `Curl_resolv_blocking`
  - `Curl_resolv_announce_start`
- Async-only APIs under `USE_CURL_ASYNC`: pollset hookup, async lookup/retrieval, lifetime management, elapsed-time reporting, partial-answer checks, address and HTTPS RR accessors.
- Optional sync and Unix-socket APIs: `Curl_sync_getaddrinfo`, `Curl_resolv_unix`.

## Control flow
The header exposes two distinct control-flow models. In synchronous builds, callers ultimately use `Curl_sync_getaddrinfo` through `Curl_resolv`/`Curl_resolv_blocking`. In async builds, callers may receive a resolve id and must later poll, inspect, retrieve, or destroy the async resolve state using the companion APIs.

The fallback macro section is significant: when async resolution is not compiled in, operations such as pollset setup, elapsed-time checks, and answer inspection are replaced by deterministic stubs. That keeps call sites uniform while making unsupported behaviors explicit through neutral values or `CURLE_NOT_BUILT_IN`.

## Dependencies
- `curl_setup.h` for platform feature selection.
- `hash.h` and `curlx/timeval.h` for cache and timeout-related types.
- Forward declarations for `Curl_easy`, `connectdata`, `Curl_multi`, `Curl_dns_entry`, `Curl_https_rrinfo`, and pollset types.

## Integration points
- Included by resolver implementations (`hostip.c`, `hostip4.c`, `hostip6.c`) and higher-level connection code.
- DNS query bits integrate with DoH/HTTPS RR support, not just A/AAAA lookups.
- `enum alpnid` bridges resolver-derived HTTPS metadata with HTTP/Alt-Svc protocol selection.

## Risks
- This header centralizes many build-variant contracts; mismatched expectations between callers and backend implementations would surface as subtle runtime issues rather than compile errors.
- Stub macros in non-async builds can make unsupported code paths appear to succeed unless callers inspect the returned sentinel values carefully.
- The `CURL_HOSTENT_SIZE` constant encodes historical platform assumptions and is only relevant for certain legacy resolver branches.

## Test/build signals
- `USE_IPV6`, `USE_CURL_ASYNC`, `USE_HTTPSRR`, `CURLRES_SYNCH`, and `USE_UNIX_SOCKETS` materially change the API surface.
- `CURLVERBOSE` exposes `Curl_resolv_query_str()` for richer diagnostics.
- The macro stubs themselves are a build signal that a given binary lacks async resolver functionality.
