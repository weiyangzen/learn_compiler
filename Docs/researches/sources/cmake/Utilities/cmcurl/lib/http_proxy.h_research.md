# Research: sources/cmake/Utilities/cmcurl/lib/http_proxy.h

## Purpose
`http_proxy.h` declares the internal API for HTTP proxy connection handling and CONNECT request creation.

## Important APIs/Data Structures
- `enum Curl_proxy_use`: distinguishes header routing contexts: direct server request, regular proxy request, or CONNECT setup.
- `Curl_http_proxy_get_destination()`: resolves the effective upstream host/port for a proxy operation.
- `Curl_http_proxy_create_CONNECT()`: builds a CONNECT `httpreq`.
- `PROXY_TIMEOUT`: default proxy timeout constant in milliseconds.
- `Curl_cf_http_proxy_query()` and `Curl_cf_http_proxy_insert_after()`: connection-filter helpers.
- `extern struct Curl_cftype Curl_cft_http_proxy`: exported proxy filter type.
- `IS_HTTPS_PROXY(t)`: macro that classifies HTTPS-capable proxy types.

## Control Flow
- The header exposes both stateless helpers (`IS_HTTPS_PROXY`, destination lookup) and filter lifecycle hooks (`insert_after`, `query`), reflecting the split between request construction and long-lived connection-filter behavior.
- `enum Curl_proxy_use` indicates that header selection logic elsewhere branches on whether the request is tunnel setup or normal proxy forwarding.

## Dependencies
- Requires `curl_setup.h` and, when proxy+HTTP are enabled, `urldata.h`.
- Uses internal types such as `struct Curl_cfilter`, `struct httpreq`, and `struct Curl_easy`.

## Integration Points
- Included by generic connection setup code and by proxy-specific subfilters that need to reuse CONNECT-building helpers.
- `IS_HTTPS_PROXY` is a lightweight utility macro for higher-level proxy-type decisions.

## Risks
- This header exposes internal transport concepts directly, so changes in filter/query semantics can ripple across the connection stack.
- `PROXY_TIMEOUT` is a policy constant here; if timeout policy changes elsewhere but not here, behavior can diverge.

## Test/Build Signals
- Main declarations are present only when both proxy and HTTP support are built in.
- The `IS_HTTPS_PROXY` macro remains available even outside that guard, so non-proxy builds can still compile code that only needs proxy-type classification.
