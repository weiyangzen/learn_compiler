# Research: sources/cmake/Utilities/cmcurl/lib/vquic/curl_quiche.h

## Purpose
This header exposes the small internal interface for curl's quiche HTTP/3 backend. It lets the broader vquic layer query the quiche version string and instantiate the quiche-based connection filter without depending on implementation internals.

## Important APIs and data structures
- `void Curl_quiche_ver(char *p, size_t len);`
  Writes the quiche version string into a caller-provided buffer.
- `CURLcode Curl_cf_quiche_create(struct Curl_cfilter **pcf, struct Curl_easy *data, struct connectdata *conn, struct Curl_sockaddr_ex *addr);`
  Builds the HTTP/3 connection filter backed by quiche.
- Forward declarations for `Curl_cfilter` and `Curl_easy` keep the header lightweight relative to the implementation.

## Control flow
The header itself is declarative only. In builds with `USE_QUICHE`, `vquic.c` uses these declarations to report the active QUIC backend version and to construct the backend-specific filter selected for HTTP/3 connections.

## Dependencies
- Gated by `curl_setup.h`, `!CURL_DISABLE_HTTP`, and `USE_QUICHE`.
- Pulls in `quiche.h` and OpenSSL's `ssl.h`, reflecting the implementation's OpenSSL dependency.

## Integration points
- Consumed by `vquic.c` as the quiche backend selection interface.
- Paired directly with `curl_quiche.c`, which defines the actual filter and protocol logic.

## Risks
- Tight inclusion of quiche/OpenSSL headers means API or ABI churn there can break internal builds quickly.
- Because the interface is only available under `USE_QUICHE`, callers must remain consistently feature-guarded.

## Test/build signals
- The main validation signal is clean compilation in a quiche-enabled build.
- Since the header is thin, most meaningful testing happens through integration paths that call the declared constructor and version helper.
