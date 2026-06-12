# Research: sources/cmake/Utilities/cmjsoncpp/src/lib_json/json_tool.h

## Purpose
This internal header centralizes small low-level helpers used by JsonCpp reader and writer code. It handles locale-sensitive numeric normalization, UTF-8 encoding of Unicode code points, and integer-to-string conversion helpers that support the parser and serializer implementations.

## Important APIs/data structures
- `getDecimalPoint()` queries the current C locale unless locale support is compiled out.
- `codePointToUTF8(unsigned int cp)` converts a Unicode code point into a UTF-8 `Json::String`.
- `uintToStringBufferSize` and `UIntToStringBuffer` define the scratch buffer contract expected by numeric serialization helpers.
- `uintToString(LargestUInt value, char*& current)` writes digits backward into a caller-provided buffer.
- `fixNumericLocale`, `fixNumericLocaleInput`, and `fixZerosInTheEnd` are iterator-based post-processing helpers for decimal formatting/parsing.

## Control flow
This file is purely inline helper logic. Callers invoke:
- `codePointToUTF8` during string unescaping in the reader.
- `uintToString` and the buffer typedef during integer serialization in the writer.
- `fixNumericLocale` and `fixZerosInTheEnd` after floating-point formatting.
- `fixNumericLocaleInput` before locale-sensitive numeric parsing when needed.

The routines are simple loops with no hidden state except `localeconv()` access in `getDecimalPoint`.

## Dependencies
- Includes `json/config.h` for JsonCpp fundamental typedefs such as `String` and `LargestUInt`.
- Optionally includes `<clocale>` when locale support is enabled.
- Relies on standard pointer/iterator semantics and the current C locale.

## Integration points
- `json_reader.cpp` uses `codePointToUTF8` while decoding `\uXXXX` escape sequences.
- `json_writer.cpp` uses the integer buffer helpers and locale-fixing routines when turning numeric `Json::Value` instances into JSON text.
- Because the header is marked internal, it is intended only for JsonCpp implementation units, not public consumers.

## Risks
- Locale-dependent numeric rewriting is subtle; incorrect use can silently corrupt decimal separators if input/output expectations differ.
- `codePointToUTF8` does not validate semantic Unicode edge cases beyond its range buckets, so callers must ensure code points are already normalized.
- The helper API is low-level and buffer-oriented; misuse of `uintToString` requires callers to honor the backward-writing contract and buffer size constant.

## Test/build signals
- The header contains no standalone tests or build rules, but its functions are indirectly exercised by any reader/writer tests covering Unicode escapes, locale-sensitive floats, and integer rendering.
- The presence of `JSONCPP_NO_LOCALE_SUPPORT` and legacy `NO_LOCALE_SUPPORT` compatibility indicates build-time configuration coverage matters.
