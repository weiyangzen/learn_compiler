# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-23.c

## Purpose
- Tests conversion from signed and unsigned `_BitInt` values into `float` and `double`.
- Covers exact values, rounded values, and overflow to `+/-inf` for magnitudes beyond the destination floating type's range.

## Important APIs/Data Structures
- `testflt_*` and `testfltu_*`
- `testdbl_*` and `testdblu_*`
- Signed and unsigned source arrays for 135, 192, and 575 bits.
- Floating golden arrays include `__builtin_inff()` for expected infinities.

## Control Flow
- Each helper is a single `_BitInt` to floating return cast.
- `main` iterates over 34-element input tables for each width and checks the cast result against the precomputed float or double result array.

## Dependencies
- `__FLT_MANT_DIG__ == 24` for `float` coverage.
- `__DBL_MANT_DIG__ == 53` for `double` coverage.
- Width guards at 135, 192, and 575 bits.

## Integration Points
- Runtime validation of narrowing conversions from arbitrary-width integers to IEEE floating formats.
- The file checks both front-end constant handling and backend runtime conversion paths.

## Risks
- Rounding of large integers to floating point is easy to mis-handle at mantissa boundaries.
- Overflow cases must produce the correct infinity sign rather than wrapping or trapping.
- Comparison against floating golden values assumes deterministic IEEE behavior on supported targets.

## Test/Build Signals
- `dg-do run` with `target bitint`.
- Built under strict C23 mode.
- Expensive-run guards skip selected optimized and LTO variants unless enabled.
