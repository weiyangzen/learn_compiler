# Research: sources/gcc/libgcc/config/arc/ieee-754/fixsfsi.S

## Purpose
Implements `__fixsfsi`, converting a single-precision float to signed 32-bit integer on ARC with truncation toward zero.

## Important APIs/Data Structures
Exports `__fixsfsi` and uses the float bit layout directly: 8-bit exponent, 23-bit fraction, sign bit. The key transient values are the unbiased shift count and the mantissa with its implicit leading 1 restored.

## Control Flow
Inputs with magnitude below 1.0 branch to `.Lret0or1`, which synthesizes small signed integer results from the exponent/sign bits. Larger values extract the exponent, rebuild the mantissa, shift left or right according to the exponent, and negate the final integer when the original float was negative.

## Dependencies
Includes `arc-ieee-754.h` for shared register conventions, though the function mostly manipulates `r0` directly as a packed float. It relies only on basic ARC integer shifts and condition codes.

## Integration Points
Included by `lib1funcs.S` as the single-to-int soft-float conversion helper. Compiler-emitted casts from `float` to `int` reach this symbol when no hardware conversion instruction is available.

## Risks
There is no explicit handling of NaN or overflow beyond raw bit manipulation, so semantic expectations come from libgcc conventions rather than obvious code structure. Small-result synthesis near `1.0` is encoded in compact bit tricks that are easy to misread.

## Test/Build Signals
The debug harness compares against `__fixsfsi_c`. Good tests include signed zero, denormals, values just below and above 1.0, exact integers, negatives, and large magnitudes near 32-bit range limits.
