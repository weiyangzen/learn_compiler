# Research: sources/cmake/Utilities/cmcurl/lib/cf-haproxy.h

## Purpose
This header declares the HAProxy PROXY-protocol connection filter interface.

## Important APIs/Data Structures
- `Curl_cf_haproxy_insert_after(struct Curl_cfilter *cf_at, struct Curl_easy *data)` inserts the filter.
- `extern struct Curl_cftype Curl_cft_haproxy` exposes the filter type.

## Control Flow
There is no executable logic in the header. The declarations are available whenever proxy support is enabled.

## Dependencies
- Includes `curl_setup.h` and `urldata.h`.
- Relies on cfilter types and curl core declarations from the wider codebase.

## Integration Points
- Used by connection setup code that wants to emit HAProxy PROXY protocol bytes before regular application traffic.
- The exported filter type participates in the generic filter-chain API.

## Risks
- Inclusion of `urldata.h` makes this header heavier than the proxy header stubs; internal users need to be consistent about include ordering.
- As with the other filter headers, guard drift from the implementation would break feature-specific builds.

## Test/Build Signals
- The simple declaration-only surface indicates most verification will happen through integration tests that exercise filter insertion and resulting wire bytes rather than unit tests against the header itself.
