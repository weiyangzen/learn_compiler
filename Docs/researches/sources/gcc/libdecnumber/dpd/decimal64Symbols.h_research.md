# Research: sources/gcc/libdecnumber/dpd/decimal64Symbols.h

## Purpose
This header remaps decimal64 and shared DPD helper symbols to libgcc-private names when required.

## Important APIs/Data Structures
There are no data structures. It renames the decimal64 API, `decDigitsFromDPD`, `decDigitsToDPD`, combination-field tables, and the shared `DPD2BIN`/`BIN2DPD` tables.

## Control Flow
Behavior is entirely conditional preprocessing under `IN_LIBGCC2`, including explicit `#undef`/`#define` replacement for the shared tables.

## Dependencies
The header depends on `IN_LIBGCC2` and is normally included from `decimal64.h`.

## Integration Points
Because `decimal64.c` provides shared DPD helpers consumed by the other DPD modules, this symbol header is effectively part of the shared-infrastructure namespace policy, not just decimal64’s local API.

## Risks
An inconsistency here would be particularly disruptive because the implementation file exports helpers used across widths. Namespace drift could therefore break multiple modules at once.

## Test/Build Signals
The comments about shared use of `DPD2BIN` and `BIN2DPD` highlight the intended integration model. Link-time validation across mixed decimal modules is the key practical test.
