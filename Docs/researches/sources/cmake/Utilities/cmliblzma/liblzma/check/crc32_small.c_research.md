# Research: sources/cmake/Utilities/cmliblzma/liblzma/check/crc32_small.c

## Purpose
Provides a size-optimized CRC32 implementation for builds that prefer smaller code and data over throughput.

## Important APIs/Data Structures
- `uint32_t lzma_crc32_table[1][256]` stores the single-byte transition table.
- `crc32_init()` fills the table from the IEEE polynomial `0xEDB88320`.
- `lzma_crc32(...)` is the exported byte-at-a-time checksum API.

## Control Flow
Initialization happens either from a constructor or through `mythread_once` in `lzma_crc32_init`. The exported `lzma_crc32` complements the seed, iterates over input bytes using one table lookup plus a right shift per byte, and complements the final value.

## Dependencies
Depends on `check.h` for types, public macros, and `mythread_once`.

## Integration Points
Acts as the fallback/public CRC32 provider in size-constrained builds where the fast multi-table implementation is not selected.

## Risks
Runtime table initialization must occur exactly once before use. Because the implementation is byte-serial, large inputs will be much slower than `crc32_fast.c`.

## Test/Build Signals
Conditional compilation around `HAVE_FUNC_ATTRIBUTE_CONSTRUCTOR` changes initialization behavior. Presence of a writable global table is also a signal that this path is meant for compact builds rather than immutable precomputed-data builds.
