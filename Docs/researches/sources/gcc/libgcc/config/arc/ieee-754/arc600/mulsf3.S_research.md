# Research: sources/gcc/libgcc/config/arc/ieee-754/arc600/mulsf3.S

## Purpose
Provides an ARC600-specific `__mulsf3` implementation that avoids DSP and mul64 instructions. It computes a single-precision product through a shift-and-add significand multiply loop and then performs IEEE-754 normalization and rounding.

## Important APIs/Data Structures
Exports `__mulsf3` and uses `.L7f800000` and `.L7fffffff` constants to manage exponent and sign fields. It depends on `../arc-ieee-754.h` for operand layout and uses a 24-iteration `lp` loop to form the mantissa product.

## Control Flow
The function first classifies operands as normal, denormal, infinity, or NaN, normalizing denormals when possible. The core multiply loop accumulates the product bits into `r6:r7`, after which the routine normalizes the leading bit, rounds, merges exponent/sign, and branches to `.Linfinity` or denormal-right-shift handling when the exponent is out of range.

## Dependencies
Includes `../arc-ieee-754.h` and assumes only baseline ARC600 integer operations plus loop hardware. It is an alternative implementation to the generic XMAC, DSP, and mul64 single-precision multiply helpers.

## Integration Points
Included from `lib1funcs.S` when ARC600 without special multiply hardware is targeted. It fills the ABI slot for compiler-emitted `__mulsf3` calls.

## Risks
Because the product is generated in a serialized loop, off-by-one mistakes in loop count, carry propagation, or denormal pre-normalization would affect many cases at once. The exceptional-case paths reuse state established before normalization, so refactors must preserve those assumptions precisely.

## Test/Build Signals
The debug wrapper compares against `__mulsf3_c`, documenting the intended oracle. Useful testing includes zero and denormal operands, infinity and NaN propagation, and normal products that barely overflow or underflow the single-precision exponent range.
