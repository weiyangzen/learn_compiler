# Research: sources/cmake/Utilities/cmcurl/lib/noproxy.h

## Purpose
Declares curl's internal no-proxy decision helper used to determine whether a hostname or IP should bypass proxy settings.

## Important APIs/Data Structures
- `bool Curl_check_noproxy(const char *name, const char *no_proxy);`
- No local structs or enums are defined in the header.

## Control Flow
- The header contains no runtime control flow.
- When proxy support is disabled, the declaration disappears under `#ifndef CURL_DISABLE_PROXY`.

## Dependencies
- Includes `curl_setup.h` for the `bool` type and build configuration macros.
- Depends on the implementation in `noproxy.c`.

## Integration Points
- Higher-level proxy configuration code includes this header to access the single no-proxy decision function.
- The declaration is intentionally narrow: all parsing and matching details stay encapsulated in `noproxy.c`.

## Risks
- Build-time omission under `CURL_DISABLE_PROXY` means callers must not assume the helper exists in proxy-disabled builds.
- Because the API is a single boolean decision, callers need external context if they want to explain why a target matched or failed.

## Test/Build Signals
- Feature gating under `CURL_DISABLE_PROXY` is the primary build signal.
- No tests or unit annotations are present in the header itself.
