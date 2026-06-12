# Research: sources/gcc/libgcc/config/arc/ieee-754/arc-ieee-754.h

## Purpose
This header adapts the ARC IEEE-754 assembly helpers to target endianness and instruction-set differences.

## Important APIs/Data Structures
It defines operand register aliases `DBL0L`, `DBL0H`, `DBL1L`, and `DBL1H` based on endianness, plus a set of mnemonic alias macros (`add_l`, `j_l`, `bxor_l`, etc.) and multiply-high selectors `MPYHU`/`MPYH`.

## Control Flow
Its only flow is preprocessor selection for little-endian versus big-endian register mapping and for choosing multiply instructions on `__HS__`/`__EM__` versus older cores.

## Dependencies
It depends on ARC compiler predefined macros describing endianness and core family.

## Integration Points
`adddf3.S` includes this header to keep operand and instruction naming portable across ARC variants while staying readable.

## Risks
An incorrect endianness mapping would swap high/low words and completely break arithmetic helpers. Multiply-instruction selection must also match the targeted core.

## Test/Build Signals
The signal is successful assembly and correct arithmetic behavior on both little-endian and big-endian configurations that use this header.
