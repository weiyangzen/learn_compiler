# Research: sources/cmake/Utilities/cmcurl/lib/vtls/rustls.h

## Purpose
This header is the minimal public declaration point for the rustls VTLS backend. Its job is to expose the backend registration object when `USE_RUSTLS` is enabled and otherwise stay inert.

## Important APIs/data structures
- `extern const struct Curl_ssl Curl_ssl_rustls;` is the only exported symbol. It identifies the rustls backend implementation and lets generic VTLS code dispatch lifecycle and I/O operations through the standard `struct Curl_ssl` vtable.
- The header intentionally does not expose backend-private state such as `struct rustls_ssl_backend_data`; those details remain encapsulated in `rustls.c`.

## Control flow
The header has no executable control flow. At integration time, code that includes this header can reference `Curl_ssl_rustls`, and the generic VTLS layer will later call the function pointers stored in that object for connect, shutdown, send, receive, random generation, cleanup, and related operations.

## Dependencies
- The only direct dependency is `curl_setup.h`, which provides the `USE_RUSTLS` feature gate and base curl compile environment.
- The actual backend contract depends indirectly on the definition of `struct Curl_ssl`, but this header keeps that dependency implicit by exporting only the symbol declaration.

## Integration points
- This header is an inclusion point for the generic VTLS backend selection code and any compilation unit that needs to reference `Curl_ssl_rustls`.
- Its effectiveness depends entirely on `rustls.c` providing a matching `Curl_ssl_rustls` definition with the expected `struct Curl_ssl` layout.

## Risks
- The header is simple, but drift between the declaration here and the implementation in `rustls.c` would break backend registration at link time.
- Because it exposes no private types, any code that needs rustls internals must not try to expand this header’s role; doing so would erode encapsulation and couple more code to backend-specific details.
- Misconfigured build flags around `USE_RUSTLS` could cause missing-symbol or missing-backend issues even though this header itself is minimal.

## Test/build signals
- Successful compilation with and without `USE_RUSTLS` is the primary build signal.
- Successful linkage of translation units that reference `Curl_ssl_rustls` confirms the declaration matches the implementation.
- Runtime backend enumeration or selection tests that instantiate the rustls backend indirectly validate this header’s sole exported symbol.
