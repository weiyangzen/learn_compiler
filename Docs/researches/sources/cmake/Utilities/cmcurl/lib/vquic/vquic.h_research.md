# Research: sources/cmake/Utilities/cmcurl/lib/vquic/vquic.h

## Purpose
This header declares the public internal interface for curl's vquic subsystem. It gives the rest of libcurl a backend-neutral way to initialize QUIC support, query version strings, create HTTP/3 filters, open qlog files, and validate whether a connection may use HTTP/3.

## Important APIs and data structures
- `Curl_quic_ver(char *p, size_t len)`: returns the active backend version string.
- `int Curl_vquic_init(void)`: performs one-time QUIC library initialization when needed.
- `Curl_qlogdir(...)`: opens a qlog output file based on the QUIC source connection id.
- `Curl_cf_quic_create(...)`: factory for the concrete HTTP/3 connection filter.
- `extern struct Curl_cftype Curl_cft_http3;`: the backend-defined HTTP/3 filter type.
- `Curl_conn_may_http3(...)`: validates request/transport suitability for HTTP/3.

## Control flow
The header itself is declarative. In HTTP/3-enabled builds, callers initialize QUIC support through `Curl_vquic_init()`, validate a candidate connection with `Curl_conn_may_http3()`, then create the transport-specific filter through `Curl_cf_quic_create()`. In non-HTTP/3 builds the header intentionally collapses `Curl_vquic_init()` to a constant success macro and leaves `Curl_conn_may_http3()` as the fallback error path implemented elsewhere.

## Dependencies
- Depends on curl core types such as `Curl_cfilter`, `Curl_easy`, `connectdata`, and `Curl_sockaddr_ex`.
- Guarded by `!CURL_DISABLE_HTTP && USE_HTTP3` for most declarations.

## Integration points
- Included by higher-level connection code that wants to negotiate HTTP/3 without caring which backend is compiled in.
- Connected to both backend-specific constructors declared in `curl_ngtcp2.h` and `curl_quiche.h` through `vquic.c`.

## Risks
- The exported `Curl_cft_http3` symbol is backend-defined, so builds must ensure exactly one backend provides it.
- Because `Curl_vquic_init()` becomes a macro in non-HTTP/3 builds, callers need to tolerate different linkage behavior across configurations.

## Test/build signals
- Clean compilation across HTTP/3-enabled and disabled builds is the main signal.
- Meaningful runtime validation comes from successful backend creation, qlog setup, and HTTP/3 eligibility rejection messages.
