# Research: sources/cmake/Utilities/cmcurl/lib/strequal.c

## Purpose
Implements curl's locale-independent case-insensitive string comparison helpers for ASCII-safe protocol text.

## Important APIs/Data Structures
- Internal helpers `casecompare()` and `ncasecompare()` do the actual comparison work.
- Public APIs are `curl_strequal()` and `curl_strnequal()`.
- Relies on `Curl_raw_toupper()` from `strcase.c` rather than libc `strcasecmp`.

## Control Flow
- Both helper routines compare byte-by-byte after ASCII uppercasing.
- Full comparison succeeds only if both strings terminate together.
- Bounded comparison succeeds when `n` bytes match or when both strings hit equal terminal characters before the limit.
- Public wrappers treat two null pointers as equal.

## Dependencies
- Includes `strcase.h` for portable case mapping.
- Uses only lightweight scalar logic; no platform-specific branches.

## Integration Points
- Core utility for protocol keyword matching across curl, including URL-option parsing and capability parsing in files such as `smtp.c` and `telnet.c`.
- Supports the `checkprefix` macro declared in `strcase.h`.

## Risks
- Comparison semantics are intentionally limited to ASCII-safe input; non-ASCII protocol text would not get locale-aware or Unicode-aware folding.
- `curl_strnequal(NULL, NULL, 0)` returns false because the null-equality fallback also checks `n`, which is easy to miss.

## Test/Build Signals
- The file comment references historical locale bugs as the reason for custom comparison logic.
- No explicit unit-test markers or build guards are present.
