# Research: sources/gcc/libgcc/config/libbid/_addsub_sd.c

## Purpose
This file binds GCC decimal add and subtract helper names for _Decimal32 to the underlying libbid implementation.

## Important APIs/Data Structures
The file exports width-specific add/sub helpers and uses unions appropriate to _Decimal32. BID64 arithmetic via decimal32 promotion determines which low-level helper family is called.

## Control Flow
It promotes both decimal32 operands to BID64, performs the actual add or subtract there, then narrows the result back to decimal32.

## Dependencies
Depends on the common libbid wrapper headers and on the selected BID add/sub routines for rounding, exception, and special-value semantics.

## Integration Points
Used when the compiler lowers decimal addition or subtraction to a runtime call instead of inline instructions.

## Risks
The wrapper is simple, so main risks are selecting the wrong width-specific helper or changing the decimal32 promotion/narrowing convention.

## Test/Build Signals
Build signals are successful header inclusion and type availability for the requested decimal mode. Runtime signals are correct decimal add/sub results, including special values.
