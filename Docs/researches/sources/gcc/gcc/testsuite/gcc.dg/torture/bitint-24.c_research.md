# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-24.c

## Purpose
- Mirrors `bitint-23.c` for `long double` and `_Float128` destinations.
- Verifies wide `_BitInt` to floating conversion with broader exponent range and higher precision than `float` or `double`.

## Important APIs/Data Structures
- `testldbl_*` and `testldblu_*`
- `testflt128_*` and `testflt128u_*`
- Signed and unsigned source arrays for 135, 192, and 575 bits.
- Golden floating arrays are encoded directly in `main`.

## Control Flow
- Helper functions return a simple cast from `_BitInt` to the target floating type.
- `main` iterates over each source array and checks every cast result against the expected `long double` or `_Float128` value.

## Dependencies
- `__LDBL_MANT_DIG__ == 64`
- `__FLT128_MANT_DIG__ == 113`
- Width guards at 135, 192, and 575 bits.

## Integration Points
- Extends conversion testing to formats with enough range to keep very large values finite.
- Especially relevant for targets where `_Float128` is implemented through software support.

## Risks
- Large finite results still require exact sign and exponent handling even without infinity.
- `_Float128` and `long double` backend support differs by target, so target gating is essential.
- Precision loss near mantissa boundaries can produce subtle off-by-one floating encodings.

## Test/Build Signals
- Runtime testsuite case for `target bitint`.
- Uses `-std=c23`.
- Expensive test skips apply to some optimization and LTO runs.
