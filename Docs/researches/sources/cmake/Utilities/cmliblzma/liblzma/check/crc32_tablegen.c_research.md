# Research: sources/cmake/Utilities/cmliblzma/liblzma/check/crc32_tablegen.c

## Purpose
Standalone generator for CRC32 lookup tables, producing either the normal CRC table headers or the alternate LZ hash table used elsewhere in liblzma.

## Important APIs/Data Structures
- `crc32_table[8][256]` is the generator’s working storage.
- `init_crc32_table()` computes slices from polynomial `0xEDB88320`.
- `print_crc32_table()` and `print_lz_table()` emit C source text.
- `main()` selects output based on `LZ_HASH_TABLE`.

## Control Flow
The program initializes the tables, optionally byte-swaps them for big-endian output, then prints either `lzma_crc32_table` or `lzma_lz_hash_table`. Formatting logic ensures generated code is directly includable as a header.

## Dependencies
Depends on `<stdio.h>` and `tuklib_integer.h` for formatting macros and byte-swap helpers.

## Integration Points
This is part of the source-generation workflow for `crc32_table_be.h` and `crc32_table_le.h`, and can also generate `lz_encoder_hash_table.h` in a different mode.

## Risks
Generator bugs propagate into checked-in/generated constants and can break every CRC32 caller. The dual-purpose `LZ_HASH_TABLE` mode means changes must preserve both output contracts.

## Test/Build Signals
The header comments document the intended `gcc -std=c99` invocation and the `-DWORDS_BIGENDIAN` and `-DLZ_HASH_TABLE` switches, which are the main build signals for this file.
