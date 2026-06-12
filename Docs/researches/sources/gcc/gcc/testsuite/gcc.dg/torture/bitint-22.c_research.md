# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-22.c

## Purpose
- Extends floating-to-`_BitInt` conversion coverage to `long double` and `_Float128`.
- Verifies truncation and magnitude handling for 135-bit, 192-bit, and 575-bit signed and unsigned targets.

## Important APIs/Data Structures
- `testldbl_*` and `testldblu_*`
- `testflt128_*` and `testflt128u_*`
- Parallel floating-input and expected-integer arrays in `main`.

## Control Flow
- Each helper returns a direct cast from the source floating type to the destination `_BitInt`.
- `main` runs a simple loop for each width and source type, comparing the conversion result to a fixed golden array.

## Dependencies
- `__LDBL_MANT_DIG__ == 64` gates `long double` coverage.
- `__FLT128_MANT_DIG__ == 113` gates `_Float128` coverage.
- Width guards at 135, 192, and 575 bits.

## Integration Points
- Complements `bitint-21.c` by covering wider floating formats with larger exponents and mantissas.
- Useful for validating front-end constant parsing and runtime conversion lowering for nonstandard scalar pairs.

## Risks
- Large finite `long double` and `_Float128` inputs stress exponent-range logic.
- Signed minimum-adjacent cases can expose off-by-one saturation or truncation bugs.
- `_Float128` support is target-dependent, so this file intentionally compiles conditionally.

## Test/Build Signals
- Runtime test with `target bitint`.
- Uses `-std=c23`.
- Expensive optimization and LTO runs can be skipped.
