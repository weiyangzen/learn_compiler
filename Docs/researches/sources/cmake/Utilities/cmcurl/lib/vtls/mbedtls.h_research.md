# Research: sources/cmake/Utilities/cmcurl/lib/vtls/mbedtls.h

## Purpose
This header is the minimal public declaration surface for curl's mbedTLS backend. It exists to expose the backend registration object implemented in `mbedtls.c` to the generic TLS layer.

## Important APIs/Data Structures
- `extern const struct Curl_ssl Curl_ssl_mbedtls`: the backend vtable/descriptor that supplies all mbedTLS-specific TLS operations to libcurl.

No additional functions, structs, or macros are declared here.

## Control Flow
The header has no executable logic. Its implied control flow is via the `Curl_ssl_mbedtls` object:
1. The generic TLS layer references the descriptor.
2. The descriptor points to mbedTLS-specific init, connect, send, receive, shutdown, and cleanup functions implemented in `mbedtls.c`.
3. Backend selection elsewhere in curl decides whether this vtable becomes the active SSL provider.

## Dependencies
- Includes `curl_setup.h`.
- Visible only when `USE_MBEDTLS` is defined.
- Depends on the definition of `struct Curl_ssl` from other internal TLS headers at include sites.

## Integration Points
- `vtls` backend selection code can include this header to access the mbedTLS backend descriptor.
- The separation keeps all operational details in `mbedtls.c` while giving the rest of curl a single symbol to bind against.

## Risks
- This header intentionally exposes only one symbol, so any consumer that needs more detailed backend internals must include other headers or duplicate knowledge.
- Because the backend descriptor is an external symbol, linkage failures surface only at build/link time if `mbedtls.c` is omitted or mismatched.
- The compile guard means code that references `Curl_ssl_mbedtls` must already be synchronized with backend configuration.

## Test/Build Signals
- A successful `USE_MBEDTLS` build and link against `Curl_ssl_mbedtls` is the primary validation signal for this header.
- The header's narrow scope is itself a useful signal: behavior tests should target `mbedtls.c`, while this file mainly participates in compile-time/backend-selection checks.
