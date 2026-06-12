# Research: sources/cmake/Utilities/cmcurl/lib/cf-h1-proxy.h

## Purpose
This header declares the HTTP/1 proxy CONNECT filter interface.

## Important APIs/Data Structures
- `Curl_cf_h1_proxy_insert_after(struct Curl_cfilter *cf_at, struct Curl_easy *data)` inserts the filter into a chain.
- `extern struct Curl_cftype Curl_cft_h1_proxy` exposes the filter type descriptor.

## Control Flow
There is no runtime flow in the header. The compile guard ensures the API only exists when both proxy and HTTP support are enabled, matching the implementation's domain.

## Dependencies
- Includes `curl_setup.h`.
- Depends on connection-filter types declared elsewhere.

## Integration Points
- Used by connection bootstrap code that decides an HTTP/1 CONNECT tunnel is needed.
- Publishing `Curl_cft_h1_proxy` lets generic filter-management code inspect or instantiate this filter type.

## Risks
- The header exposes only insertion and type symbols, so all behavioral assumptions live in the `.c` implementation; callers must treat it as a black-box filter.
- Feature guards must stay aligned with implementation guards to avoid link mismatches.

## Test/Build Signals
- Tight `!CURL_DISABLE_PROXY && !CURL_DISABLE_HTTP` gating confirms this filter is not a generic tunnel layer; it is specifically bound to HTTP proxy support.
