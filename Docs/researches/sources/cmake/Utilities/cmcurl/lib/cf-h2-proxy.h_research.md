# Research: sources/cmake/Utilities/cmcurl/lib/cf-h2-proxy.h

## Purpose
This header declares the HTTP/2 proxy tunnel filter interface.

## Important APIs/Data Structures
- `Curl_cf_h2_proxy_insert_after(struct Curl_cfilter *cf, struct Curl_easy *data)` inserts the HTTP/2 proxy filter.
- `extern struct Curl_cftype Curl_cft_h2_proxy` exposes the filter descriptor.

## Control Flow
No executable control flow exists here. The API is available only when `USE_NGHTTP2` is enabled and proxy support is not disabled, which mirrors the implementation requirements.

## Dependencies
- Includes `curl_setup.h`.
- Relies on connection-filter types from the wider curl internals.

## Integration Points
- Used by connection bootstrap logic that has determined the proxy hop should be tunneled over HTTP/2.
- The exported filter type participates in generic cfilter creation, insertion, and querying.

## Risks
- Any mismatch between the compile guards here and in `cf-h2-proxy.c` would produce build or link failures in feature-matrix variants.
- The header surface is intentionally small, so callers must not assume policy details beyond "insert this filter and use it via cfilter callbacks."

## Test/Build Signals
- The explicit `USE_NGHTTP2` gate is a build signal that this feature is optional and tied to external library availability.
