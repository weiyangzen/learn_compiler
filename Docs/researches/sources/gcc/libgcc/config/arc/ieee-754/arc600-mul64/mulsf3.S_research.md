# Research: sources/gcc/libgcc/config/arc/ieee-754/arc600-mul64/mulsf3.S

## Purpose
Supplies the ARC600 mul64 version of `__mulsf3`, implementing single-precision software multiply for libgcc. It uses 64-bit integer multiplication to accelerate 24-bit significand products while preserving IEEE-754 edge-case rules.

## Important APIs/Data Structures
Exports `__mulsf3`, uses constants `.L7f800000` and `.L7fffffff`, and consumes `mlo/mhi` from `mulu64`. It inherits operand layout and register conventions from `../arc-ieee-754.h`.

## Control Flow
The normal path extracts and normalizes mantissas, multiplies them, normalizes the result fraction, rounds to nearest-even, and merges sign/exponent fields. Separate labels cover denormal normalization for either operand, NaN/infinity dispatch, and final overflow or underflow shaping.

## Dependencies
Includes `../arc-ieee-754.h` and assumes the mul64 instruction set. It is a sibling replacement for the generic, ARC600 shift-loop, and ARC600 DSP `__mulsf3` bodies.

## Integration Points
Included by `lib1funcs.S` when ARC600 mul64 soft-float libraries are built. It is the ABI-visible helper for compiler-generated single-precision multiply operations.

## Risks
The implementation uses compact condition-code-driven rounding and exceptional-case logic, so innocuous scheduling edits can affect result bits. Like the other variants, it duplicates logic instead of sharing common code, which raises the risk of divergence across target-specific implementations.

## Test/Build Signals
A debug harness exists to compare against `__mulsf3_c`. Regression tests should include denormals, signed zeros, NaNs, infinities, and product values that sit on rounding boundaries where sticky-bit handling matters.
