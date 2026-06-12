# Research: sources/cmake/Source/cm_utf8.h

## Purpose
Declares C-callable UTF-8 helper utilities shared across C and C++ code in CMake.

## Important APIs/Data Structures
- `extern unsigned char const cm_utf8_ones[256];`
- `char const* cm_utf8_decode_character(char const* first, char const* last, unsigned int* pc);`
- `int cm_utf8_is_valid(char const* s);`

## Control Flow
The header exposes two levels of use: byte-range decoding of one codepoint and whole-string validation. Callers can either iterate manually with `cm_utf8_decode_character` or rely on `cm_utf8_is_valid` for a yes/no answer.

## Dependencies
- `extern "C"` guards for mixed-language use.

## Integration Points
This header is used by utilities like `cmXMLSafe` and `codecvt` that need UTF-8 structural knowledge without a larger Unicode abstraction layer.

## Risks
The decoder API exposes raw pointers and an output parameter, so callers must manage bounds and nullability carefully. The `cm_utf8_ones` table is public, which is useful for performance-oriented code but also couples consumers to implementation detail.

## Test/Build Signals
Coverage is mostly through direct decoding tests and through consumers such as XML escaping and Windows transcoding.
