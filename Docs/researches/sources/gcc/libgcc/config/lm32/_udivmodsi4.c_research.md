# Research: sources/gcc/libgcc/config/lm32/_udivmodsi4.c

## Purpose
This file contains LM32's shared software routine for unsigned 32-bit division and remainder, parameterized by a `modwanted` flag.

## Important APIs/Data Structures
- The main API is `__udivmodsi4(USItype num, USItype den, int modwanted)`.
- Local state `bit` tracks the current quotient bit while `res` accumulates the quotient.

## Control Flow
- The first loop left-shifts the denominator and quotient bit marker until the denominator is aligned near the numerator without overflowing the top bit.
- The second loop walks the alignment back down: if the current `den` fits in `num`, the code subtracts it and sets the corresponding quotient bit in `res`.
- When the quotient-bit marker reaches zero, the function returns either the remaining numerator as remainder or the accumulated quotient depending on `modwanted`.

## Dependencies
- The file depends on `libgcc_lm32.h` for `USItype`.
- It assumes callers have already handled divide-by-zero; there is no internal guard against `den == 0`.

## Integration Points
- This helper is the software arithmetic core behind `__udivsi3`, `__umodsi3`, `__divsi3`, and `__modsi3` on LM32.
- Using one implementation for both quotient and remainder keeps the target runtime small and behaviorally consistent.

## Risks
- Because the function lacks its own zero-divisor check, accidental direct calls with `den == 0` would spin or misbehave instead of trapping cleanly.
- The top-bit overflow guard in the alignment loop is subtle and easy to break with seemingly harmless refactoring.

## Test/Build Signals
- The routine is exercised indirectly by every LM32 configuration without hardware divide or modulus support.
- Regression coverage should include exact divisibility, high-bit numerators, and cases where the denominator starts near `1 << 31`.
