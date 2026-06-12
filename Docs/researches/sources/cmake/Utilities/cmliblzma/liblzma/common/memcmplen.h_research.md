# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/memcmplen.h

## Purpose
Provides an aggressively optimized inline primitive for finding the common prefix length of two byte buffers, with several architecture-specific implementations.

## Important APIs/Data Structures
- `lzma_memcmplen(const uint8_t *buf1, const uint8_t *buf2, uint32_t len, uint32_t limit)`.
- Compile-time contract `LZMA_MEMCMPLEN_EXTRA`, whose value depends on the selected implementation path and tells callers how many bytes past `limit` may be read.

## Control Flow
The function chooses among implementations at compile time: 64-bit unaligned integer subtraction with trailing-zero count, SSE2 vector comparison for x86, generic 32-bit little- or big-endian fast paths, and a fully portable byte-by-byte fallback. Every path advances from an already-matching prefix length `len` toward `limit`, returning the first mismatch position or `limit` if no mismatch occurs.

## Dependencies
Depends on `common.h` and, conditionally, `<immintrin.h>` or `<intrin.h>` plus target-feature macros like `TUKLIB_FAST_UNALIGNED_ACCESS`, `__SSE2__`, and endianness definitions.

## Integration Points
This helper is an internal performance primitive likely consumed by LZ-style match finders and decoders elsewhere in liblzma; the header form allows inlining into hot loops.

## Risks
Callers must honor the extra-read contract by allocating and initializing slack bytes past the nominal comparison limit, otherwise fast paths may read invalid memory. The architecture-specific branches rely on subtle assumptions about endianness, unaligned access, and compiler intrinsics.

## Test/Build Signals
The file is dominated by compile-time feature selection, so coverage needs to span multiple architectures and compilers. Assertions document the integer-overflow expectations on `limit`.
