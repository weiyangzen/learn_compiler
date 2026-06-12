# Research: sources/cmake/Utilities/cmcurl/lib/curlx/snprintf.c

## Purpose
- Provides a small Windows-only `snprintf` wrapper for builds that cannot or should not use libcurl's `curl_msnprintf`.

## Important APIs/Data Structures
- Implements `curlx_win32_snprintf(char *buf, size_t maxlen, const char *fmt, ...)`.
- No custom structs or globals are used.

## Control Flow
- Compiled only on `_WIN32`.
- Returns immediately on zero-length buffers, otherwise forwards to `vsnprintf`, then forcefully writes `buf[maxlen - 1] = 0` to guarantee termination.

## Dependencies
- Depends on `curlx/snprintf.h` and `<stdarg.h>`.

## Integration Points
- Used through the `SNPRINTF` macro in the header when building test servers or other contexts without full libcurl formatting support.

## Risks
- The wrapper discards the return value from `vsnprintf`, so callers cannot learn the would-be formatted length from this API.
- Behavior is intentionally simplified relative to a full `snprintf` contract.

## Test/Build Signals
- Windows-only build coverage is required.
- The key behavioral signal is guaranteed NUL termination on truncated output.

