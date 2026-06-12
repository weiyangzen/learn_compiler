# Research: sources/cmake/Utilities/cmcurl/lib/vquic/curl_ngtcp2.h

## Purpose
This header is the narrow public interface for the ngtcp2 HTTP/3 backend inside curl's vquic layer. It exposes version-reporting and connection-filter construction without leaking the large implementation details from `curl_ngtcp2.c`.

## Important APIs and data structures
- `void Curl_ngtcp2_ver(char *p, size_t len);`
  Produces a combined backend version string for ngtcp2 and nghttp3.
- `CURLcode Curl_cf_ngtcp2_create(struct Curl_cfilter **pcf, struct Curl_easy *data, struct connectdata *conn, struct Curl_sockaddr_ex *addr);`
  Constructs the ngtcp2-backed HTTP/3 connection filter.
- Forward declarations for `struct Curl_cfilter` and inclusion of `urldata.h` keep the interface compatible with curl's connection-layer types.

## Control flow
This file has no executable logic; its control role is compile-time gating. Callers include it only when the build enables HTTP and both `USE_NGTCP2` and `USE_NGHTTP3`. At runtime, higher-level vquic selection code calls `Curl_cf_ngtcp2_create()` to install the backend-specific filter and may call `Curl_ngtcp2_ver()` for feature/version reporting.

## Dependencies
- Build guards depend on `curl_setup.h`, `CURL_DISABLE_HTTP`, `USE_NGTCP2`, and `USE_NGHTTP3`.
- It includes ngtcp2/nghttp3 crypto headers and conditionally TLS-library headers so the implementation can use compatible QUIC/TLS native handles.
- Depends on curl core types from `urldata.h`.

## Integration points
- Included by `vquic.c`, which chooses between ngtcp2 and quiche backends.
- Paired with `curl_ngtcp2.c`, where the actual `Curl_cftype` and filter logic live.
- Serves as the backend boundary seen by the rest of the vquic subsystem.

## Risks
- The header directly includes several backend headers, so API churn in ngtcp2, nghttp3, OpenSSL, or wolfSSL can break compilation even though the exported interface is small.
- Because the header is conditionally empty outside the feature macros, callers must align their own compile guards correctly or risk missing declarations.

## Test/build signals
- Primary signal is successful conditional compilation with the intended backend macros.
- Inclusion of `netinet/udp.h`, ngtcp2 crypto headers, and TLS headers indicates this header participates in platform/backend compatibility checks more than runtime tests.
