# Research: sources/gcc/libgcc/config/arc/ieee-754/adddf3.S

## Purpose
This file implements hand-optimized ARC700 double-precision IEEE-754 addition and subtraction (`__adddf3` and `__subdf3`) in assembly.

## Important APIs/Data Structures
The exported APIs are `__adddf3` and `__subdf3`. It relies on register-layout macros from `arc-ieee-754.h` (`DBL0L`, `DBL0H`, `DBL1L`, `DBL1H`) and includes optional debug wrappers that compare the assembly result against renamed C implementations like `__adddf3_c`.

## Control Flow
`__subdf3` flips the sign bit of the second operand and falls into `__adddf3`. The core flow classifies operands by exponent difference and sign, then splits into same-exponent add/subtract, small-shift align, large-shift align, infinity/NaN handling, denormal handling, and large-cancellation normalization paths. Rounding is implemented explicitly with guard bits, sticky-bit checks, and special branches for denormals and overflow to infinity.

## Dependencies
It depends on `arc-ieee-754.h`, ARC assembler support, and in debug builds on C fallback symbols plus `abort`.

## Integration Points
This is the optimized double-precision soft-float implementation that `dp-hack.h` can selectively replace or compare against generic `fp-bit.c` code.

## Risks
The implementation is intricate hand-written floating-point logic with many architecture-specific scheduling decisions. Any bug here can produce silent arithmetic miscomputations, especially around NaNs, denormals, cancellation, and rounding.

## Test/Build Signals
High-value signals are exhaustive or differential tests against a trusted software FP model, especially for infinities, NaNs, denormal inputs/results, opposite-sign cancellation, large exponent gaps, and round-to-even edge cases. Debug wrapper builds provide an internal cross-check mechanism.
