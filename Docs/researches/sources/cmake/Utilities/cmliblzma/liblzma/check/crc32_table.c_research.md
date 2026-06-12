# Research: sources/cmake/Utilities/cmliblzma/liblzma/check/crc32_table.c

## Purpose
Supplies the precomputed CRC32 lookup table with the correct endianness, or suppresses table emission entirely when the selected optimized backend does not need it.

## Important APIs/Data Structures
- Declares `extern const uint32_t lzma_crc32_table[8][256]`.
- Includes either `crc32_table_be.h` or `crc32_table_le.h` to provide the actual definition.
- Uses `NO_CRC32_TABLE` as the build-time gate.

## Control Flow
There is no runtime logic. Preprocessor checks decide whether this translation unit becomes a dummy typedef or emits the table definition through an included generated header.

## Dependencies
Depends on `common.h` for platform macros and on the generated table headers. The feature logic must match assumptions in `crc_common.h` and x86 assembly users.

## Integration Points
Feeds the generic C CRC32 code and legacy x86 assembly implementation. The comments note a coupling to `crc32_x86.S` in 32-bit x86 builds.

## Risks
If feature-detection conditions diverge from `crc_common.h`, builds can omit the table while some implementation still references it. That mismatch is explicitly called out by the file’s `FIXME`.

## Test/Build Signals
Compilation outcome depends on `HAVE_USABLE_CLMUL`, ARM64 CRC macros, encoder presence, endianness, and ISA feature macros such as `__PCLMUL__`.
