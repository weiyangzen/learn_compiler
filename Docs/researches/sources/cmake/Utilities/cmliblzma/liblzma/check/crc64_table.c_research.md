# Research: sources/cmake/Utilities/cmliblzma/liblzma/check/crc64_table.c

## Purpose
Owns the precomputed CRC64 table definition and suppresses it when the chosen optimized backend can operate without table data.

## Important APIs/Data Structures
- Declares `extern const uint64_t lzma_crc64_table[4][256]`.
- Includes `crc64_table_be.h` or `crc64_table_le.h`.
- Uses `NO_CRC64_TABLE` to turn the unit into a dummy typedef when table data is unnecessary.

## Control Flow
No runtime flow exists. Preprocessor feature tests choose between emitting the generated table or an empty placeholder type.

## Dependencies
Depends on `common.h` for build macros and the generated CRC64 table headers for the actual constants.

## Integration Points
Feeds `crc64_fast.c` and the 32-bit x86 assembly implementation. The file’s `FIXME` highlights that its omission logic is tied to x86 table users.

## Risks
Feature logic drifting from `crc_common.h` can create missing-symbol failures or dead data. The file acknowledges a known mismatch for some 32-bit x86 configurations.

## Test/Build Signals
Compilation is driven by CLMUL-related macros and endianness selection. The dummy typedef path signals a table-free optimized build.
