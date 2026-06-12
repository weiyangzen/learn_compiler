# Research: sources/cmake/Utilities/cmcurl/lib/fake_addrinfo.h

## Purpose
Declares the conditions under which the fake `getaddrinfo` layer is enabled and exposes the replacement allocation/free APIs.

## Important APIs/data structures
- `USE_FAKE_GETADDRINFO` macro definition conditions.
- `r_freeaddrinfo(struct addrinfo *res);`
- `r_getaddrinfo(const char *node, const char *service, const struct addrinfo *hints, struct addrinfo **res);`

## Control flow
- Compile-time logic enables the feature only for memdebug builds with native `getaddrinfo`, c-ares, and a sufficiently new c-ares version.

## Dependencies
- `curl_setup.h`
- Optional `<ares.h>`, `<netdb.h>`, `<arpa/inet.h>`
- Implementation in [`fake_addrinfo.c`](sources/cmake/Utilities/cmcurl/lib/fake_addrinfo.c)

## Integration points
- Included by resolver abstraction code that conditionally swaps in the fake implementation.

## Risks
- Build gating is complex; accidental drift in feature detection can leave callers with missing symbols.

## Test/build signals
- The macro definition itself is the key build signal and should be validated in configuration-specific tests.
