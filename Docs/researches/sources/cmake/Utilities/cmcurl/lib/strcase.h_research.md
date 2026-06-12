# Research: sources/cmake/Utilities/cmcurl/lib/strcase.h

## Purpose
Declares curl's locale-independent case-conversion and safe-string helper functions, plus a convenience prefix-check macro.

## Important APIs/Data Structures
- Declares `Curl_raw_toupper`, `Curl_raw_tolower`, `Curl_strntoupper`, `Curl_strntolower`, `Curl_safecmp`, and `Curl_timestrcmp`.
- Defines `checkprefix(a, b)` as `curl_strnequal(b, STRCONST(a))`, optimized for literal prefixes.

## Control Flow
- No runtime logic exists in the header.
- The macro redirects prefix checks to the shared case-insensitive comparison helper in `strequal.c`.

## Dependencies
- Includes `curl_setup.h`.
- Depends conceptually on `curl_strnequal` and `STRCONST`, which are provided elsewhere in curl.

## Integration Points
- Shared across protocol parsers and utility code that need ASCII-only case handling.
- The `checkprefix` macro is a small but common integration convenience for literal protocol keywords.

## Risks
- `checkprefix` assumes the first argument is a string literal or other compile-time-known sequence suitable for `STRCONST`.
- Consumers may overread semantic intent and use these helpers for non-ASCII text, which the implementation does not support.

## Test/Build Signals
- No build guards or tests are present here.
- Behavior depends on linked implementations in `strcase.c` and `strequal.c`.
