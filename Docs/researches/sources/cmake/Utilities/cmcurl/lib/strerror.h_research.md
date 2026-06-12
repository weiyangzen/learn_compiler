# Research: sources/cmake/Utilities/cmcurl/lib/strerror.h

## Purpose
Declares the internal SSPI-specific strerror helper needed by Windows authentication code.

## Important APIs/Data Structures
- `const char *Curl_sspi_strerror(SECURITY_STATUS err, char *buf, size_t buflen);`
- The declaration is present only when `USE_WINDOWS_SSPI` is enabled.

## Control Flow
- No executable logic appears here.
- The header exposes a buffer-filling helper rather than returning owned memory, keeping allocation policy with the caller.

## Dependencies
- Includes `curl_setup.h` for basic types and, under Windows SSPI builds, for `SECURITY_STATUS`.

## Integration Points
- Used by Windows-authentication paths such as `socks_sspi.c`.
- Backed by the implementation in `strerror.c`.

## Risks
- Callers must pass a valid output buffer and size; the contract is explicit but easy to misuse if treated like a static string API.
- Build mismatches around `USE_WINDOWS_SSPI` would hide the declaration from users that expect it.

## Test/Build Signals
- Single significant build guard: `USE_WINDOWS_SSPI`.
- No tests or additional macros are defined.
