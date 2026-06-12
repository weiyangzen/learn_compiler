# Research: sources/gcc/libgcc/config/arc/ieee-754/arc600-mul64/muldf3.S

## Purpose
Implements `__muldf3` for ARC600 targets with `mulu64`, giving libgcc a double-precision software multiply routine optimized for that instruction set. It computes the significand product from several 64-bit partial multiplies and then normalizes and rounds the result.

## Important APIs/Data Structures
Exports `__muldf3`, uses `__muldf3_support` as a helper label, and references `.L7ff00000` for exponent masking. Data movement is built around `mlo/mhi` results instead of DSP accumulators, while bit layout still comes from `../arc-ieee-754.h`.

## Control Flow
The main path multiplies low and high significand pieces, sums the partial products into a three-word fraction, and checks operands for denormal, infinity, or NaN status. Denormal cases normalize an operand and branch back into `__muldf3`, while the finishing path adjusts exponent bias, shifts the product into IEEE layout, rounds to nearest-even, and handles underflow/overflow through `.Linf_denorm`, `.Lround_frac`, and `.Linf`.

## Dependencies
Depends on `../arc-ieee-754.h` and ARC mul64 instructions. It is one of several `__muldf3` implementations conditionally included by the ARC libgcc assembly umbrella.

## Integration Points
Integrated through `lib1funcs.S` for ARC600 mul64 configurations. Its exported symbol satisfies compiler-generated `__muldf3` references and participates in the same ABI as the generic and DSP implementations.

## Risks
The function is structurally similar to the DSP and generic versions but not identical, so bug fixes must be ported carefully across variants. It also re-enters itself after denormal normalization, which can hide edge-case bugs if the normalized state is not reconstructed exactly.

## Test/Build Signals
The dormant debug block compares output with `__muldf3_c`, which is the intended semantic reference. Coverage should include denormal inputs, opposite-sign multiplication, sticky-bit-sensitive rounding, overflow to infinity, underflow to zero or denormal, and `Inf * 0` NaN behavior.
