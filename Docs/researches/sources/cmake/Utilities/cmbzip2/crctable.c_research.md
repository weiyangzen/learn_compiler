# Research: sources/cmake/Utilities/cmbzip2/crctable.c

## Purpose
This file contributes the static 256-entry CRC lookup table used by libbzip2 for block and stream integrity checking.

## Important APIs/Data Structures
Its only exported symbol is `UInt32 BZ2_crc32Table[256]`. The table is referenced through the `BZ_UPDATE_CRC`, `BZ_INITIALISE_CRC`, and `BZ_FINALISE_CRC` macros declared in `bzlib_private.h`.

## Control Flow
There is no runtime control flow in this file. Its contribution is entirely data: a precomputed AUTODIN-II/Ethernet/FDDI 32-bit CRC table that lets the rest of the library update CRCs without per-bit computation.

## Dependencies
The file includes `bzlib_private.h` for the `UInt32` type and the external declaration contract.

## Integration Points
`compress.c` and `bzlib.c` update block CRCs while ingesting data and emitting decompressed output. `decompress.c` and `bzlib.c` use the same table to recompute CRCs and compare them against stored block and combined CRC fields.

## Risks
Because the file is pure data, the main risk is silent corruption or accidental replacement of constants. Any mismatch would surface as widespread CRC failures rather than localized logic errors.

## Test/Build Signals
The comment documents the intended CRC standard, which is the main build-time signal for compatibility. Since CRC mismatches are checked on every block, existing decompression tests indirectly validate this table continuously.
