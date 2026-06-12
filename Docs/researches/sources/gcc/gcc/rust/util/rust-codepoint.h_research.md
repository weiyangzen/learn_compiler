# Research: sources/gcc/gcc/rust/util/rust-codepoint.h

## Purpose
This header defines a minimal Unicode codepoint wrapper used by UTF-8 and punycode utilities.

## Important APIs/data structures
- Constants:
  - `MAX_ASCII_CODEPOINT = 0x7F`
  - `CODEPOINT_INVALID = 0xFFFE`
- `struct Codepoint { uint32_t value; ... }`
- Helpers:
  - `static Codepoint eof()`
  - `is_eof()`
  - `is_ascii()`
  - `is_supplementary_character()`
  - `std::string as_string()`
  - equality/inequality operators.

## Control flow
- The type is a light value wrapper. Most methods are simple numeric predicates over `value`.
- `eof()` uses `UINT32_MAX` as a sentinel outside normal Unicode space.
- The actual UTF-8 emission logic for `as_string()` is declared here and implemented elsewhere.

## Dependencies
- Includes `rust-system.h`.

## Integration points
- `rust-punycode.cc` iterates over `std::vector<Codepoint>` from `Utf8String`.
- Any Unicode-aware lexer or string utility can use the same small abstraction instead of manipulating raw integers.

## Risks
- `CODEPOINT_INVALID` and `eof()` are separate sentinels with different meanings; callers must not conflate them.
- The header documents `Codepoint(uint32_t value)` as “encoded UTF-8 value,” but the surrounding API treats it more like a Unicode scalar value, so wording is slightly muddy.

## Test/build signals
- No tests appear in this header.
- Correctness is indirectly exercised by utilities such as punycode encoding and any UTF-8 string handling that depends on `as_string()`.
