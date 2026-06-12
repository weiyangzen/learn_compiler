# Research: sources/cmake/Utilities/cmcurl/lib/curlx/winapi.c

## Purpose
Wraps Windows API error-code formatting so the rest of libcurl can generate stable, human-readable diagnostics without leaking or corrupting `errno` or `GetLastError()` state.

## Important APIs/data structures
- `curlx_get_winapi_error(DWORD err, char *buf, size_t buflen)`: tries to fetch a localized system message for a Win32 error code.
- `curlx_winapi_strerror(DWORD err, char *buf, size_t buflen)`: public wrapper that always returns a buffer string and preserves prior error state.

## Control flow
- `curlx_get_winapi_error()` rejects zero-length buffers, calls `FormatMessageA`, truncates the result at the first newline, strips a trailing `\r`, and returns `NULL` when no text is available.
- `curlx_winapi_strerror()` snapshots `GetLastError()` and `errno`, populates `buf`, and chooses between verbose formatting and a generic `"No error"`/`"Error"` string depending on `CURLVERBOSE`.
- Before returning, it restores both `errno` and the Win32 last-error value if the formatting path altered them.

## Dependencies
- `_WIN32` build gate.
- `curlx/snprintf.h` and `curlx/strcopy.h` for safe fallback formatting.
- Declarations in [`winapi.h`](sources/cmake/Utilities/cmcurl/lib/curlx/winapi.h).

## Integration points
- Used by diagnostics and platform error-reporting code when failures originate from Win32 APIs rather than POSIX-style `errno`.
- Keeps logging code independent of `FormatMessageA` details.

## Risks
- Error strings are returned in the local code page, which is useful for console output but not a Unicode-safe interface.
- Fallback formatting in non-verbose builds intentionally discards the actual numeric code.

## Test/build signals
- Entire implementation is Windows-only.
- The state-preservation logic is a good regression target because logging helpers often accidentally stomp process-global error state.
