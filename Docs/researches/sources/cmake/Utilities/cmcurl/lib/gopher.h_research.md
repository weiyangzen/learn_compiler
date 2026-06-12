# Research: sources/cmake/Utilities/cmcurl/lib/gopher.h

## Purpose
Declares the internal protocol handler objects for Gopher and secure Gopher.

## Important APIs/Data Structures
- `extern const struct Curl_protocol Curl_protocol_gopher`
- `extern const struct Curl_protocol Curl_protocol_gophers`

## Control Flow
- No runtime logic here.
- The declarations allow curl’s URL/protocol dispatch layer to register plain `gopher://` and TLS-enabled `gophers://` support.

## Dependencies
- `struct Curl_protocol` from the core protocol framework.
- Entire header content is gated by `CURL_DISABLE_GOPHER`.

## Integration Points
- Consumed by higher-level protocol registration and dispatch code.
- Implementations live in `gopher.c`.

## Risks
- Very low; the main risk is declaration drift if handler names or availability change.

## Test/Build Signals
- Build coverage should confirm the handler symbols exist only in Gopher-enabled builds.
