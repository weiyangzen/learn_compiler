# Research: sources/cmake/Utilities/cmcurl/lib/smtp.h

## Purpose
Declares the SMTP protocol handler entry point so the rest of libcurl can register SMTP support without exposing the implementation details in `smtp.c`.

## Important APIs/Data Structures
- `extern const struct Curl_protocol Curl_protocol_smtp;` is the only public symbol in this header.
- The declaration is hidden when `CURL_DISABLE_SMTP` is defined.

## Control Flow
- There is no runtime logic in this header.
- Callers include it to obtain the protocol vtable symbol, then dispatch SMTP work through the generic `Curl_protocol` interface.

## Dependencies
- Depends on the forward declaration environment established by `curl_setup.h`.
- Relies on the definition of `struct Curl_protocol` from the wider libcurl build, though this header does not include that type directly.

## Integration Points
- Used by protocol-registration code that selects the SMTP handler at runtime.
- Mirrors `telnet.h` in pattern: a small guarded protocol-export header per protocol module.

## Risks
- Minimal on its own; the main risk is build mismatch if `CURL_DISABLE_SMTP` differs across translation units.
- Because it exposes only the vtable, consumers cannot accidentally couple to `smtp.c` internals.

## Test/Build Signals
- Build signal is the `CURL_DISABLE_SMTP` guard.
- No tests, macros, or inline behavior are defined here.
