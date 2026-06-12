# Research: sources/cmake/Utilities/cmzstd/lib/common/bits.h

## Purpose

`bits.h` collects low-level bit-twiddling primitives used across Zstandard's common code. It provides fast count-leading-zero/count-trailing-zero helpers, common-byte counting, high-bit lookup, and fixed-width rotate-right operations with compiler- and architecture-specific fast paths.

## Important APIs and Data Structures

Important helpers are `ZSTD_countTrailingZeros32/64()`, `ZSTD_countLeadingZeros32/64()`, `ZSTD_NbCommonBytes(size_t)`, `ZSTD_highbit32(U32)`, and `ZSTD_rotateRight_U64/U32/U16()`. The file also contains fallback De Bruijn lookup tables for the 32-bit zero-count routines.

## Control Flow

Most functions follow the same structure: assert nonzero input, try an intrinsic or compiler builtin path (`_tzcnt`, `_lzcnt`, `__builtin_ctz`, `__builtin_clz`, etc.), and fall back to portable arithmetic when intrinsics are unavailable. `ZSTD_NbCommonBytes()` branches on endianness and pointer width using `MEM_isLittleEndian()` and `MEM_64bits()`. The rotate helpers mask the shift count and combine left/right shifts to avoid undefined behavior.

## Dependencies

The file includes `mem.h` and relies on its integer typedefs and endian/word-size helpers. Some branches also depend on macros like `STATIC_BMI2` and compiler feature macros provided through the wider build configuration.

## Integration Points

`entropy_common.c`, `bitstream.h`, and other performance-sensitive code call these helpers when decoding normalized counts, parsing Huffman/FSE metadata, or manipulating rolling hashes and bit containers. The functions are header-only specifically so callers can inline them on hot paths.

## Risks

These helpers sit close to undefined-behavior boundaries: zero inputs, overshifts, and compiler-specific intrinsics all need careful guarding. The code does that with assertions and masked counts, but release builds still assume callers respect the nonzero preconditions. Performance portability is also a concern because a wrong feature macro can silently select a slower or incompatible path.

## Test/Build Signals

Good signals include unit tests against known bit patterns on 32-bit and 64-bit hosts, sanitizer runs that stress edge conditions, and successful compilation across GCC/Clang/MSVC/ICC-style environments where different intrinsic branches are selected.
