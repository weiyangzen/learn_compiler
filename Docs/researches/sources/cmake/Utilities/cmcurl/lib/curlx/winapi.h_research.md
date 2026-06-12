# Research: sources/cmake/Utilities/cmcurl/lib/curlx/winapi.h

## Purpose
Declares small Windows-only helpers for converting `GetLastError()` codes into printable strings.

## Important APIs/data structures
- `WINAPI_ERROR_LEN`: suggested temporary buffer size.
- `curlx_get_winapi_error(...)`
- `curlx_winapi_strerror(...)`

## Control flow
- No runtime logic in the header.

## Dependencies
- `_WIN32` compile gate.
- Implementation in [`winapi.c`](sources/cmake/Utilities/cmcurl/lib/curlx/winapi.c).

## Integration points
- Included by Win32-specific callers that need buffered error text.

## Risks
- Symbols do not exist on non-Windows builds.

## Test/build signals
- Thin declaration header; successful Windows builds verify the contract shape.
