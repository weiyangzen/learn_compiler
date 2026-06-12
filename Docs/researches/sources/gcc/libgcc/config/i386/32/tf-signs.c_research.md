# Research: sources/gcc/libgcc/config/i386/32/tf-signs.c

## Purpose
Implements x86 32-bit TFmode sign helpers by rewriting the sign bit of a `__float128` value through a packed union overlay.

## Important APIs/Data Structures
- `union _FP_UNION_Q` exposes the sign, exponent, and fraction fields of the TFmode representation.
- `__copysigntf3` copies the sign from one operand to another.
- `__fabstf2` clears the sign bit.

## Control Flow
Each helper loads one or two values into the union overlay, mutates only the sign bitfield, and returns the repacked floating-point value.

## Dependencies
Depends on the target TFmode representation matching the packed union layout used here.

## Integration Points
These are libgcc runtime entry points used when the compiler cannot inline equivalent sign-manipulation operations.

## Risks
Bitfield layout and packing are ABI-sensitive, so representation drift would silently break both helpers.

## Test/Build Signals
Build signal is successful compilation with `__float128` support. Runtime signal is correct behavior for finite values, zeros, infinities, and NaNs.
