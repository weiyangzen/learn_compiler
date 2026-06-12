# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-21.c

## Purpose
- Tests conversion from `float` and `double` into signed and unsigned `_BitInt` values.
- Captures truncation toward zero, handling of small negative inputs for unsigned targets, and conversion of large finite values near width limits.

## Important APIs/Data Structures
- `testflt_*` and `testfltu_*` for 135, 192, and 575 bits.
- `testdbl_*` and `testdblu_*` for the same widths.
- `main` stores floating inputs and expected integer outputs in parallel arrays.

## Control Flow
- Each helper is a single return cast from floating point to `_BitInt`.
- `main` iterates through each input array and compares the helper result to a golden integer array.
- Separate loops cover signed and unsigned conversions for `float` and `double`.

## Dependencies
- `__FLT_MANT_DIG__ == 24` gates the `float` cases.
- `__DBL_MANT_DIG__ == 53` gates the `double` cases.
- `_BitInt` width guards enable 135, 192, and 575-bit coverage.

## Integration Points
- Front-end and middle-end check for scalar conversion semantics between IEEE floating types and arbitrary precision-width integers.
- The test is especially relevant to libcall or expansion paths for very wide targets.

## Risks
- Rounding mode expectations are fixed to C truncation semantics.
- Negative-to-unsigned conversion from floating point is sensitive to undefined or implementation-defined corners, so the chosen cases stay within GCC's expected runtime behavior.
- Very large finite literals can expose exponent-range handling bugs.

## Test/Build Signals
- `dg-do run` on `target bitint`.
- Compiles with `-std=c23 -pedantic-errors`.
- Expensive optimization and LTO runs may be skipped.
