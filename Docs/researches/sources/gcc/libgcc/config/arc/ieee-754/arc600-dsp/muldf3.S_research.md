# Research: sources/gcc/libgcc/config/arc/ieee-754/arc600-dsp/muldf3.S

## Purpose
Implements `__muldf3` for ARC600 DSP targets, providing IEEE-754 double-precision multiplication in assembly for libgcc soft-float builds. The routine multiplies normalized significands with DSP 64-bit accumulator instructions and then normalizes, rounds, or denormalizes the result.

## Important APIs/Data Structures
Exports `__muldf3` and uses a companion label `__muldf3_support` for debugger-friendly entry tracing. Important local state includes the exponent mask constant `.L7ff00000`, accumulator registers `acc1/acc2`, and bitfield extraction based on `arc-ieee-754.h`.

## Control Flow
The main entry forms the 128-bit partial product from low-word and high-word pieces, checks the exponent fields for zero or all-ones, and either stays on the normal multiply path or diverts to `.Ldenorm_dbl0`, `.Ldenorm_dbl1`, or `.Linf_nan`. The tail logic computes exponent bias correction, shifts the product into place, performs round-to-nearest-even, and uses `.Linf_denorm`, `.Lround_frac`, and `.Lret0_2` to resolve overflow, underflow, and exact zero returns.

## Dependencies
Depends on `../arc-ieee-754.h` for register aliases and endian mapping of `DBL0*`/`DBL1*`. It is one of several variant implementations included conditionally from `lib1funcs.S`.

## Integration Points
This file is the ARC600 DSP replacement for the generic double multiply body and is selected during libgcc assembly aggregation. It services compiler-emitted `__muldf3` calls from generated code and other libgcc helpers that need double multiplication semantics.

## Risks
The code combines normalization, sticky-bit synthesis, and DSP accumulator movement in a compact sequence that is sensitive to both pipeline timing and endian assumptions. Denormal operand swapping and re-entry via `b.d __muldf3` make the control flow harder to reason about than a straight-line C implementation.

## Test/Build Signals
The disabled debug block compares against `__muldf3_c`, indicating a direct reference implementation exists. Validation should cover denormal times normal, `Inf * 0`, NaN propagation, overflow to infinity, underflow to denormal/zero, and both endian configurations supported by `arc-ieee-754.h`.
