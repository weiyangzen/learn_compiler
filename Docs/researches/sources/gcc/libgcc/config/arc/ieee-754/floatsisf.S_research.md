# Research: sources/gcc/libgcc/config/arc/ieee-754/floatsisf.S

## Purpose
Implements both `__floatsisf` and `__floatunsisf`, converting signed or unsigned 32-bit integers into single-precision floats on ARC.

## Important APIs/Data Structures
Exports `__floatsisf` and `__floatunsisf` from the same body. The routine uses a shared normalization path, a bias constant `0x9d`, and packed rounding information stored transiently in `r1`.

## Control Flow
`__floatunsisf` enters directly with the raw integer, while `__floatsisf` first takes the absolute value and adjusts the exponent bias for sign handling. Both paths normalize the source, split off the rounding bits, shift the significant bits into position, synthesize the float exponent, and optionally round up before returning.

## Dependencies
Includes `arc-ieee-754.h` for consistency with the rest of the ARC soft-float suite, though the implementation primarily manipulates plain integer registers. It depends on `norm`, rotates, and flag-based rounding.

## Integration Points
Included from `lib1funcs.S` as the integer-to-float conversion helpers. GCC uses these symbols for signed and unsigned casts to `float`.

## Risks
The signed and unsigned entry points share most code but differ in subtle bias/sign setup, so refactors can break one mode without affecting the other. Rounding is encoded through compact flag logic around `r1`, making tie behavior easy to disturb accidentally.

## Test/Build Signals
The debug harness compares both entry points against their C counterparts. Regression tests should include zero, powers of two, negative signed values, large unsigned values, and operands that require rounding because they exceed 24 bits of precision.
