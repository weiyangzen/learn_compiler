# Research: sources/cmake/Utilities/cmlibuv/src/idna.h

## Purpose
This header declares the internal IDNA and UTF-8 decode interface used by libuv’s hostname and text-conversion code. It is intentionally narrow: one low-level UTF-8 decoder and one domain-to-ASCII converter.

## Important APIs/Data Structures
- `unsigned uv__utf8_decode1(const char** p, const char* pe);` decodes one code point and advances the cursor even across invalid multibyte sequences.
- `ssize_t uv__idna_toascii(const char* s, const char* se, char* d, char* de);` converts a UTF-8 domain name to ASCII/Punycode and returns either a byte count including the terminator or a negative libuv error code.
- There are no structs; this header exposes function contracts only.

## Control Flow
- No executable flow exists here. The comments define the intended cursor-advancement and error-handling semantics that `idna.c` implements.
- `uv__utf8_decode1()` is documented as consuming bad sequences fully, which is important for callers that scan arbitrary byte ranges.

## Dependencies
- `uv.h` is required for `ssize_t` and libuv error-code conventions.
- The implementation dependency is `idna.c`.

## Integration Points
- Internal networking/resolver code can include this header when it needs IDNA conversion without exposing those helpers as part of the public API.
- The UTF-8 decoder contract is shared by other logic in `idna.c`, especially the Punycode label scanner.

## Risks
- Because the API is internal and low-level, misuse of the pointer-range contract can lead to partial decoding or buffer overreads in callers.
- The comment-level behavior is important; if implementation and documentation drift, downstream parsing logic will fail in subtle ways.

## Test/Build Signals
- The small surface area suggests unit-style coverage should focus on `idna.c`, not this header directly.
- Build sensitivity is low, but the header must stay consistent with `idna.c` return semantics and `uv.h` type definitions.
