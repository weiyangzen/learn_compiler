# Research: sources/gcc/libga68/ga68-unistr.c

## Purpose
This file provides the runtime Unicode conversion layer for `libga68`, largely adapted from gnulib’s `unistr` module and extended to support strided UCS-4 buffers used by Algol 68 arrays and strings.

## Important APIs/Data Structures
Important exported APIs are `_libga68_u32_cmp2`, `_libga68_u8_mbtouc`, `_libga68_u8_uctomb`, `_libga68_u32_to_u8`, and `_libga68_u8_to_u32`. Internal helpers include `_libga68_u32_cmp` and `_libga68_u8_mbtoucr`. The key “data structure” is the convention that UCS-4 sequences may be stored with a byte stride, which the compare and conversion routines normalize to element strides.

## Control Flow
The file splits into three responsibilities. Comparison functions lexicographically compare strided UTF-32 data. Decode functions parse UTF-8 byte sequences, returning replacement characters or error markers on incomplete/invalid input. Encode/convert functions walk an input sequence, grow result buffers with the runtime allocator, and either emit a NUL-terminated UTF-8 string or a packed UTF-32 vector. `_libga68_u32_to_u8` treats invalid code points as `EILSEQ`, while `_libga68_u8_to_u32` rejects malformed UTF-8 using `_libga68_u8_mbtoucr`.

## Dependencies
It depends on `ga68.h`, `errno`, `memcpy`, and the allocation layer. Public conversion APIs intentionally mix “internal free required” buffers for UTF-8 with GC-aware public allocation for UTF-32 results.

## Integration Points
`ga68-posix.c` uses these routines everywhere it crosses the runtime boundary between Algol 68 strings and host strings. The comparison helper likely supports generated string ordering logic elsewhere in the runtime or compiler output.

## Risks
Ownership is subtle because `_libga68_u32_to_u8` returns buffers that callers must free with `_libga68_free_internal`, while `_libga68_u8_to_u32` may return GC-managed memory. Error policy also differs by helper: some invalid UTF-8 yields U+FFFD for single-character reads, while bulk conversion treats malformed input as hard `EILSEQ`.

## Test/Build Signals
Good signals are correct handling of ASCII, multibyte BMP characters, 4-byte UTF-8, surrogates rejected on encode, incomplete multibyte sequences, and strided input arrays. Buffer growth and shrink paths in both conversion directions are especially worth stressing.
