# Research: sources/gcc/libgcc/config/arc/ieee-754/addsf3.S

## Purpose
This file implements hand-optimized ARC700 single-precision IEEE-754 addition and subtraction (`__addsf3` and `__subsf3`) in assembly.

## Important APIs/Data Structures
The exported APIs are `__addsf3` and `__subsf3`. In debug mode the file also uses renamed C fallbacks like `__addsf3_c` and `__subsf3_c` for result checking before dispatching to the assembly implementation.

## Control Flow
Like the double-precision version, subtraction flips the second operand’s sign and falls into the add path. The routine then classifies by exponent difference, sign relationship, and special values, with dedicated paths for infinities/NaNs, equal-exponent add, shifted alignment, subtraction normalization, denormal generation, cancellation, and overflow to infinity. Guard-bit and tie-to-even logic are implemented explicitly in integer registers.

## Dependencies
It depends on `arc-ieee-754.h`, ARC assembler support, and optionally `abort` plus renamed generic C helpers in debug builds.

## Integration Points
This is the optimized single-precision counterpart to `adddf3.S`, coordinated with `fp-hack.h` for symbol selection and optional debug comparison.

## Risks
All the usual hand-written soft-float risks apply, especially subtle rounding and denormal corner cases. Because it is tuned for ARC700 rather than ARC600, performance-oriented instruction choices may not generalize to other cores.

## Test/Build Signals
Strong signals are differential tests against a trusted IEEE-754 implementation across NaNs, infinities, denormals, exact cancellation, and round-to-even boundaries. Debug-mode wrapper builds can catch divergence from the generic C implementation.
