# Research: sources/gcc/libgcc/config/arc/ieee-754/eqsf2.S

## Purpose
Implements `__eqsf2`, the single-precision equality comparison helper for ARC soft-float code. Its observable output is the processor zero flag.

## Important APIs/Data Structures
Exports hidden function `__eqsf2` and documents input/output through comments: `r0` and `r1` in, zero flag out, `r12` clobbered. It depends on `arc-ieee-754.h` for consistent operand conventions across the comparison helpers.

## Control Flow
The routine first checks raw bit equality and, if unequal, treats combined sign-magnitude zero specially while making any NaN compare unequal. When the bits match, it still runs a NaN-detection sequence so identical NaN bit patterns do not report equality.

## Dependencies
Includes `arc-ieee-754.h` and uses ARC condition flags directly instead of returning a scalar. NaN detection is based on exponent/fraction bit masks encoded inline.

## Integration Points
Selected into `lib1funcs.S` as the ARC single-precision equality helper. GCC can target this symbol when lowering floating equality operations in soft-float mode.

## Risks
Flag-only return conventions are subtle and make misuse easy outside the expected compiler-generated call pattern. The fast raw-bit-equality path can be misleading to readers because it still needs the later NaN guard to preserve IEEE behavior.

## Test/Build Signals
The debug harness compares against `__eqsf2_c`. Regression tests should include identical NaN bit patterns, `+0` and `-0`, equal normals, and unequal values that differ only in low mantissa bits.
