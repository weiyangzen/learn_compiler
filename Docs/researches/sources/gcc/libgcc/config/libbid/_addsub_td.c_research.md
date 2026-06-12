# Research: sources/gcc/libgcc/config/libbid/_addsub_td.c

## Purpose
This file binds GCC decimal add and subtract helper names for _Decimal128 to the underlying libbid implementation.

## Important APIs/Data Structures
The file exports width-specific add/sub helpers and uses unions appropriate to _Decimal128. BID128 arithmetic determines which low-level helper family is called.

## Control Flow
It decodes the two decimal128 operands into BID128 bits, calls the selected add or subtract primitive, and returns the repacked result.

## Dependencies
Depends on the common libbid wrapper headers and on the selected BID add/sub routines for rounding, exception, and special-value semantics.

## Integration Points
Used when the compiler lowers decimal addition or subtraction to a runtime call instead of inline instructions.

## Risks
The wrapper is simple, so main risks are selecting the wrong width-specific helper or changing the decimal32 promotion/narrowing convention.

## Test/Build Signals
Build signals are successful header inclusion and type availability for the requested decimal mode. Runtime signals are correct decimal add/sub results, including special values.
