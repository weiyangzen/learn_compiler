# Research: sources/cmake/Utilities/cmcurl/lib/vtls/apple.h

## Purpose

This header declares libcurl's Apple-specific certificate verification interface. It defines the callback contract for obtaining DER-encoded peer certificates and exposes the VTLS helper that asks Apple's Security framework to validate a certificate chain.

## Important APIs and Data Structures

- `typedef CURLcode Curl_vtls_get_cert_der(...)` defines the callback signature used to fetch the DER bytes for the `i`th certificate from an active TLS backend.
- `Curl_vtls_apple_verify(...)` is the public verifier entry point. It accepts the active cfilter, easy handle, peer identity, certificate count, DER callback/user data, and optional OCSP response bytes.
- The header uses forward declarations for `struct Curl_cfilter`, `struct Curl_easy`, and `struct ssl_peer` to keep the interface narrow and avoid pulling in heavier TLS headers.

## Control Flow

1. The header includes `curl_setup.h`.
2. Under `USE_APPLE_SECTRUST`, it forward-declares the small set of types needed by the verifier API.
3. It declares the DER callback type first, then the `Curl_vtls_apple_verify()` function that consumes that callback.

## Dependencies

- Gated by `USE_APPLE_SECTRUST`.
- Depends on `curl_setup.h` for `CURLcode` and base type definitions.
- Couples to libcurl's TLS stack through the forward-declared cfilter/easy/peer types and the implementation in `apple.c`.

## Integration Points

- Serves as the interface boundary between VTLS backends that can expose certificate DER blobs and the Apple SecTrust verification helper in `apple.c`.
- Allows backends to reuse one common Apple trust implementation instead of each backend building its own Security.framework glue.
- The forward declarations make this header easy to include from multiple VTLS components without causing large dependency fan-out.

## Risks

- The interface assumes the caller can provide a stable certificate count plus DER bytes indexed from `0..num_certs-1`; mismatches between callback behavior and that contract will break verification.
- The API surface is intentionally minimal, so any change to OCSP handling, peer naming requirements, or certificate-fetch semantics will ripple through all Apple-aware VTLS backends.
- Because the implementation is availability-sensitive, callers must only use this interface in builds where `USE_APPLE_SECTRUST` is configured consistently with platform support.

## Test and Build Signals

- `USE_APPLE_SECTRUST` is the primary build signal that this interface is active.
- The single exported function and callback typedef indicate a deliberately narrow integration surface, which is useful when validating backend wiring.
- Successful compilation of Apple-enabled VTLS code against this header confirms that the verifier contract remains stable and that no extra platform headers are required at the call site.
