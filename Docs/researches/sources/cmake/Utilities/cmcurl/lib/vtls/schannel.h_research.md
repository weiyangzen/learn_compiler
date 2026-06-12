# Research: sources/cmake/Utilities/cmcurl/lib/vtls/schannel.h

## Purpose
Declares the public Schannel vtls backend surface consumed by the generic TLS layer. This header is the narrow bridge between `vtls.c` and the Schannel implementation/verification files.

## Important APIs/data structures
- `extern const struct Curl_ssl Curl_ssl_schannel;`: backend vtable instance registered by `schannel.c`.
- `CURLcode Curl_verify_host(struct Curl_cfilter *cf, struct Curl_easy *data);`: Schannel-specific hostname verification entry point.
- `CURLcode Curl_verify_certificate(struct Curl_cfilter *cf, struct Curl_easy *data);`: Schannel-specific certificate chain verification entry point.
- Included types from `curl_sspi.h`, `cfilters.h`, and `urldata.h` define the SSPI environment, filter handle, and transfer state needed by these APIs.

## Control flow
- The generic vtls layer includes this header so it can select `Curl_ssl_schannel` as the active backend when Schannel is compiled in.
- `schannel.c` calls the two verification functions declared here after the SSPI handshake when Schannel cannot or should not rely on automatic validation.
- No implementation logic lives in the header; it is a declaration-only contract guarded by `USE_SCHANNEL`.

## Dependencies
- `curl_setup.h` for feature flags and platform setup.
- Windows Schannel declarations from `<schannel.h>`.
- Curl internal declarations from `curl_sspi.h`, `cfilters.h`, and `urldata.h`.

## Integration points
- `vtls.c` references `Curl_ssl_schannel` alongside other TLS backends.
- `schannel_verify.c` provides the implementations of `Curl_verify_host()` and `Curl_verify_certificate()`.
- `schannel.c` includes this header to invoke verification helpers without exposing those functions to unrelated code.

## Risks
- The contract is intentionally small; mismatches between this header and the implementations in `schannel.c` / `schannel_verify.c` would surface as backend integration failures at compile time.
- Because the comments explicitly say only `vtls.c` should call/use Schannel backend functions, broader direct dependencies would be an architectural violation.

## Test/build signals
- The declarations exist only when `USE_SCHANNEL` is set, so build matrix coverage must include Schannel-enabled Windows configurations.
- Since the backend object is declared here and defined elsewhere, successful linking is a direct signal that the Schannel backend has been wired correctly.
