# Research: sources/cmake/Utilities/cmcurl/lib/rtsp.h

## Purpose
This header is the narrow internal RTSP entry point for cmcurl. It exposes the RTSP protocol descriptor and the header parser hook that other transfer code can call without depending on RTSP implementation details.

## Important APIs/data structures
- `CURLcode Curl_rtsp_parseheader(struct Curl_easy *data, const char *header)`: internal parser for RTSP response/request headers.
- `extern const struct Curl_protocol Curl_protocol_rtsp`: protocol vtable registration object.
- Disabled-build fallback: when `CURL_DISABLE_RTSP` is set, `Curl_rtsp_parseheader(x, y)` becomes a macro returning `CURLE_NOT_BUILT_IN`.

## Control flow
The file is entirely preprocessor-driven. In RTSP-enabled builds it publishes declarations; in disabled builds it redirects parser calls to an immediate error code. There is no runtime logic here beyond that substitution.

## Dependencies
- `struct Curl_easy`
- `struct Curl_protocol`
- `CURLcode`
- The compile-time feature flag `CURL_DISABLE_RTSP`

## Integration points
- The protocol registry can bind RTSP URLs to `Curl_protocol_rtsp`.
- RTSP transfer code can call `Curl_rtsp_parseheader()` while processing protocol headers.
- `setopt.c` in this subset also exposes RTSP-specific options, so this header is part of the larger RTSP enablement surface.

## Risks
- The disabled-build macro changes a function call into a constant error path, so callers must tolerate RTSP being compiled out.
- Because the header exposes only declarations, type mismatches or behavior drift between declaration and implementation would not be caught here except at link/build time.

## Test/build signals
- Strong build signal: `#ifndef CURL_DISABLE_RTSP`.
- Successful RTSP-enabled builds must provide `Curl_rtsp_parseheader` and `Curl_protocol_rtsp`; disabled builds should still compile because the parser name resolves to `CURLE_NOT_BUILT_IN`.
