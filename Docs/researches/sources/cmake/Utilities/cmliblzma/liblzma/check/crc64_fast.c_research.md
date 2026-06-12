# Research: sources/cmake/Utilities/cmliblzma/liblzma/check/crc64_fast.c

## Purpose
Implements the fast CRC64 path for liblzma, pairing a generic slice-by-four algorithm with optional runtime dispatch to CLMUL acceleration.

## Important APIs/Data Structures
- `lzma_crc64(const uint8_t *buf, size_t size, uint64_t crc)` is the exported API.
- `crc64_generic(...)` is the portable multi-table implementation.
- `crc64_func_type` and `crc64_func` manage late binding when both generic and optimized variants are available.

## Control Flow
The public API may force tiny inputs down the generic path, otherwise it calls the resolved function pointer. The generic implementation complements the seed, byte-swaps on big-endian targets, aligns to four bytes, consumes aligned words through `lzma_crc64_table`, then handles the tail and final complement.

## Dependencies
Depends on `check.h`, `crc_common.h`, and optionally `crc_x86_clmul.h`. It requires `lzma_crc64_table` when the generic path is present.

## Integration Points
Used anywhere liblzma needs CRC64 checks, especially `.xz` stream integrity handling. Dispatch and table-omission rules must match `crc_common.h` and `crc64_table.c`.

## Risks
The same concurrency caveat as CRC32 applies to first-call dispatch. Big-endian handling differs slightly via `A1`, so regressions can appear only on minority targets. The file also documents a known table-omission limitation for 32-bit x86.

## Test/Build Signals
Controlled by `CRC64_GENERIC`, `CRC64_ARCH_OPTIMIZED`, `CRC_USE_GENERIC_FOR_SMALL_INPUTS`, and constructor support macros. Comments describe size/performance tradeoffs for unconditional arch-optimized builds.
