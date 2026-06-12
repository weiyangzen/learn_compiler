# Research: sources/cmake/Source/cm_utf8.c

## Purpose
Implements low-level UTF-8 validation and single-codepoint decoding utilities used by other CMake text-processing helpers.

## Important APIs/Data Structures
- `cm_utf8_ones[256]` is a lookup table that counts leading one bits in a byte.
- `cm_utf8_decode_character` decodes one codepoint from a byte range.
- `cm_utf8_is_valid` validates an entire NUL-terminated string.
- Internal tables `cm_utf8_mask` and `cm_utf8_min` support decoding and overlong-sequence checks.

## Control Flow
`cm_utf8_decode_character` reads the first byte, classifies it by lead-byte shape, then consumes continuation bytes as needed, building the codepoint while rejecting invalid leading bytes, malformed continuations, truncated sequences, overlong encodings, surrogate halves, and codepoints beyond `0x10FFFF`. `cm_utf8_is_valid` repeatedly calls the decoder until the string ends or decoding fails.

## Dependencies
- Standard `strlen`.
- C linkage exposed by the companion header.

## Integration Points
This file is used by higher-level XML and encoding code that needs deterministic UTF-8 validation without depending on larger Unicode libraries.

## Risks
The decoder is intentionally low-level and assumes callers pass correct byte-range bounds. It validates Unicode scalar values but does not normalize or otherwise transform text. Because `cm_utf8_is_valid` requires a NUL-terminated string, it is not suitable for arbitrary byte buffers without copying or manual bounds management.

## Test/Build Signals
Tests should cover ASCII, valid multibyte sequences, overlong encodings, surrogate codepoints, truncated sequences, invalid continuation bytes, and boundary codepoints like `0x10FFFF`.
