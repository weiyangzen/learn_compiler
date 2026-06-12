# Research: sources/cmake/Utilities/cmcurl/lib/strcase.c

## Purpose
Provides locale-independent ASCII case conversion and a few string helpers that curl uses when libc case APIs would be unsafe or inconsistent across locales.

## Important APIs/Data Structures
- Static `touppermap[256]` and `tolowermap[256]` provide deterministic ASCII-only mappings.
- `Curl_raw_toupper()` and `Curl_raw_tolower()` expose byte-stable character conversion.
- `Curl_strntoupper()` and `Curl_strntolower()` copy-and-convert bounded strings.
- `Curl_safecmp()` compares nullable strings safely.
- `Curl_timestrcmp()` performs a content-independent-time comparison bounded by the shorter string length.

## Control Flow
- Conversion functions are table lookups rather than locale-sensitive libc calls.
- Bounded copy functions stop on NUL or after `n` bytes.
- `Curl_timestrcmp()` accumulates XOR differences across the two strings and avoids early exit on content mismatch.

## Dependencies
- Includes `strcase.h` and indirectly relies on standard `strcmp`.
- No platform-specific dependencies beyond `curl_setup.h`.

## Integration Points
- Backstops `strequal.c` and any other internal code needing stable case handling for protocol tokens and ASCII-safe comparisons.
- `Curl_timestrcmp()` is relevant to credential or token comparisons where early-exit differences are undesirable.

## Risks
- The mappings are intentionally ASCII-only; using them for locale or Unicode case folding would be incorrect.
- `Curl_timestrcmp()` still leaks the shorter string length, so it is not a full constant-time secret comparison primitive.

## Test/Build Signals
- No feature guards or unit-test markers appear in the file.
- The file comment explicitly documents why libc `toupper()`/`tolower()` are avoided.
