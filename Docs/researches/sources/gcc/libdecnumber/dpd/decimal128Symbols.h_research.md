# Research: sources/gcc/libdecnumber/dpd/decimal128Symbols.h

## Purpose
This header remaps decimal128 and shared DPD helper symbols for libgcc builds, preventing collisions with other decimal-support code in the same executable.

## Important APIs/Data Structures
There are no data structures. The substantive content is the rename list for `decimal128*` APIs, shared DPD helper functions `decDigitsFromDPD` and `decDigitsToDPD`, combination tables `COMBEXP` and `COMBMSD`, and the shared lookup tables `DPD2BIN` and `BIN2DPD`.

## Control Flow
The file applies renames only under `IN_LIBGCC2`. It also explicitly `#undef`s `DPD2BIN` and `BIN2DPD` before remapping them, which prevents clashes when both DPD-format support and decFloat support are present.

## Dependencies
It depends on `IN_LIBGCC2` and is normally included through `decimal128.h`.

## Integration Points
The rename of shared DPD tables matters beyond decimal128 itself because those tables are reused by decimal32/64 and by `decSingle`/`decQuad` support. This file therefore participates in cross-module namespace hygiene.

## Risks
Shared-table remaps are particularly sensitive: if one module sees remapped names and another sees public names, duplicate definitions or unresolved references can follow. Maintaining the shared helper set consistently across symbol headers is important.

## Test/Build Signals
The comments about shared DPD table reuse are a direct build-design signal. Successful mixed decimal support linkage is the main validation target.
