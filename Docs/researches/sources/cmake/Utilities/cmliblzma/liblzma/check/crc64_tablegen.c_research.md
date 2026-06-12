# Research: sources/cmake/Utilities/cmliblzma/liblzma/check/crc64_tablegen.c

## Purpose
Standalone generator for the CRC64 lookup table headers checked into the source tree.

## Important APIs/Data Structures
- `crc64_table[4][256]` stores generated slices.
- `init_crc64_table()` computes the table from the ECMA-182 polynomial.
- `print_crc64_table()` emits a C definition of `lzma_crc64_table`.
- `main()` runs generation and printing.

## Control Flow
The program initializes four slices, optionally byte-swaps them for big-endian output, then prints formatted C source containing `UINT64_C(...)` initializers.

## Dependencies
Depends on `<stdio.h>` and `tuklib_integer.h` for formatting helpers, integer macros, and byte swapping.

## Integration Points
Used only in source generation, but its output is compiled into `crc64_table.c` through the generated headers.

## Risks
As with any code generator, a subtle arithmetic or formatting bug propagates into checked-in constants and breaks all runtime CRC64 users.

## Test/Build Signals
The file documents the intended compiler command and the `-DWORDS_BIGENDIAN` switch used to generate the alternate header.
