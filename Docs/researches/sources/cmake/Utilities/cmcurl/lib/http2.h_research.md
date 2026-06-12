# Research: sources/cmake/Utilities/cmcurl/lib/http2.h

## Purpose
`http2.h` declares cmcurl/libcurl's internal HTTP/2 control surface. It exposes upgrade/switch helpers, diagnostics, allocator hooks for nghttp2, and the exported HTTP/2 connection-filter type.

## Important APIs/Data Structures
- `DEFAULT_MAX_CONCURRENT_STREAMS`: provisional peer limit used before a SETTINGS frame updates it.
- `Curl_http2_ver()`: version-string helper.
- `Curl_http2_request_upgrade()`: emits upgrade headers for HTTP/1.1-to-h2c style switching.
- `Curl_h2_http_1_1_error()`: interprets a specific nghttp2 stream error.
- `Curl_http2_may_switch()`, `Curl_http2_switch()`, `Curl_http2_switch_at()`, `Curl_http2_upgrade()`: the main transition and attachment APIs.
- `Curl_nghttp2_malloc/free/calloc/realloc()`: allocator callbacks passed into nghttp2.
- `extern struct Curl_cftype Curl_cft_nghttp2`: exported filter type.

## Control Flow
- The declared functions split HTTP/2 entry into three modes: pre-request upgrade header creation, explicit prior-knowledge filter switching, and post-101 connection upgrade.
- The header also defines the no-nghttp2 fallback behavior: macros turn the switch helpers into `CURLE_UNSUPPORTED_PROTOCOL` or `FALSE`, preventing callers from branching on missing symbols.

## Dependencies
- Requires `USE_NGHTTP2` for the full API surface.
- Uses nghttp2 types in verbose builds and internal libcurl types such as `struct dynbuf`, `struct Curl_easy`, `struct connectdata`, and `struct Curl_cfilter`.

## Integration Points
- This header is the handshake point between generic HTTP code and the concrete HTTP/2 transport filter.
- Proxy logic, ALPN handling, and request-building code can include this header to decide whether HTTP/2 switching is available and to attach the filter.

## Risks
- The mix of real declarations and macro fallbacks means callers must be careful about build-configuration differences when testing or refactoring.
- Because this is an internal header, any signature change propagates across multiple transport/protocol modules.

## Test/Build Signals
- Conditional compilation is central: `USE_NGHTTP2` selects real APIs, otherwise compatibility macros/stubs are expected to satisfy callers.
- Verbose frame-printing support is only available when `CURLVERBOSE` is enabled.
- A successful build links this header's declarations against `http2.c` or against the fallback macro/stub path.
