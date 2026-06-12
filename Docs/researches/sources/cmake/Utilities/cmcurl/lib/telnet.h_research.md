# Research: sources/cmake/Utilities/cmcurl/lib/telnet.h

## Purpose
Declares the TELNET protocol handler symbol so the rest of libcurl can bind the TELNET implementation without exposing its internal state machine structures.

## Important APIs/Data Structures
- `extern const struct Curl_protocol Curl_protocol_telnet;`
- The declaration is present only when TELNET support is enabled.

## Control Flow
- No runtime behavior is implemented here.
- The header simply exports the protocol vtable that `telnet.c` defines.

## Dependencies
- Relies on `curl_setup.h` for build configuration and common types.
- Gated by `CURL_DISABLE_TELNET`.

## Integration Points
- Used by curl's protocol registration logic to attach TELNET support.
- Mirrors the minimal export pattern used by `smtp.h`.

## Risks
- Independent risk is negligible; main failure mode is inconsistent compile-time `CURL_DISABLE_TELNET` usage across translation units.

## Test/Build Signals
- Single meaningful build signal is the `CURL_DISABLE_TELNET` guard.
- No tests or inline code exist in this header.
