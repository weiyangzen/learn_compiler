# Research: sources/cmake/Utilities/cmcurl/include/curl/mprintf.h

## Purpose
`mprintf.h` publishes libcurl-provided printf-style helpers. They mirror standard formatting functions while routing allocation and symbol ownership through libcurl.

## Important APIs/data structures
- Printf wrappers: `curl_mprintf`, `curl_mfprintf`, `curl_msprintf`, `curl_msnprintf`.
- `va_list` forms: `curl_mvprintf`, `curl_mvfprintf`, `curl_mvsprintf`, `curl_mvsnprintf`.
- Allocating forms: `curl_maprintf`, `curl_mvaprintf`.
- Compile-time format-check macro: `CURL_TEMP_PRINTF(fmt, arg)`.

## Control flow
This header is a flat function declaration surface. Callers choose a stack-buffer, file, or allocated-string path and call the corresponding wrapper. On compilers that support GNU-style format attributes and when `CURL_NO_FMT_CHECKS` is not set, the declarations request compile-time format/argument validation.

## Dependencies
- Includes `<stdarg.h>`, `<stdio.h>`, and local `curl.h` for `CURL_EXTERN`.
- Depends on compiler feature macros such as `__GNUC__`, `__clang__`, `__IAR_SYSTEMS_ICC__`, and MinGW-specific `__MINGW_PRINTF_FORMAT`.

## Integration points
- Integrates with code that wants libcurl-owned formatting entry points, especially where symbol naming or allocation conventions should stay inside curl’s portability layer.
- `curl_maprintf` and `curl_mvaprintf` pair naturally with `curl_free` from `curl.h` if they allocate using curl’s memory hooks.
- The macro attributes make this header part of the compile-time diagnostics surface, not just runtime functionality.

## Risks
- Format strings remain a correctness boundary; on unsupported compilers the attribute checks collapse to no-ops.
- The allocating functions return `char *`, so ownership must be tracked correctly.
- Because the declarations shadow standard library behavior semantically, callers may over-assume exact libc compatibility without checking libcurl’s own implementation.

## Test/build signals
- Presence of `CURL_TEMP_PRINTF` with compiler-specific attributes is a build signal that format warnings should fire on supported toolchains.
- MinGW has a dedicated compatibility branch, indicating this header is part of Windows portability validation.
- Compilation against the allocating and `va_list` forms provides coverage for curl’s custom formatting ABI.
