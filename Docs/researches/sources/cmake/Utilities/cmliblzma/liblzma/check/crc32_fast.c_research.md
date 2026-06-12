# Research: sources/cmake/Utilities/cmliblzma/liblzma/check/crc32_fast.c

## Purpose
Implements the fast CRC32 path used by liblzma. It provides a generic slice-by-eight implementation and, when enabled, runtime dispatch to architecture-specific backends such as x86 CLMUL or ARM64 CRC instructions.

## Important APIs/Data Structures
- `lzma_crc32(const uint8_t *buf, size_t size, uint32_t crc)` is the exported checksum API.
- `crc32_generic(...)` is the portable table-driven implementation.
- `crc32_func_type` and `crc32_func` hold the selected implementation when both generic and optimized code are built.

## Control Flow
`lzma_crc32` optionally routes tiny inputs to the generic path, otherwise calls the resolved function pointer. Resolution happens either in a constructor (`crc32_set_func`) or on first use via `crc32_dispatch`. The generic routine complements the seed, normalizes endianness, aligns the buffer, processes eight-byte chunks with `lzma_crc32_table`, then handles the tail and complements the result again.

## Dependencies
Depends on `check.h` and `crc_common.h` for API declarations, byte/shift helpers, table layout macros, endianness helpers, and feature-selection macros. It includes `crc_x86_clmul.h` or `crc32_arm64.h` when optimized backends are configured.

## Integration Points
This is the main CRC32 implementation used by Block/Header/check code throughout liblzma. Its dispatch logic must stay consistent with table emission in `crc32_table.c` and feature selection in `crc_common.h`.

## Risks
The lock-free first-call resolver assumes all racing threads pick the same backend. Small-input heuristics can shift performance substantially. Alignment and endianness handling are correctness-sensitive, especially because the slice-by-eight loop mixes table lookups with native-endian reads.

## Test/Build Signals
Build behavior is controlled by `CRC32_GENERIC`, `CRC32_ARCH_OPTIMIZED`, `CRC_USE_GENERIC_FOR_SMALL_INPUTS`, and `HAVE_FUNC_ATTRIBUTE_CONSTRUCTOR`. The file’s comments document expected performance tradeoffs and show that constructor availability changes initialization strategy.
