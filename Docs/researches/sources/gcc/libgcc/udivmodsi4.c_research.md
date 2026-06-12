# Research: sources/gcc/libgcc/udivmodsi4.c

## Purpose
Implements the unsigned SI-mode divide/modulo core used by `__udivsi3` and `__umodsi3`. It shares the same shift-subtract structure as the HI-mode version but operates on `unsigned long` carriers.

## Important APIs/data structures
Exports `unsigned long __udivmodsi4(unsigned long num, unsigned long den, int modwanted)`. The key working variables are `bit` for quotient-bit alignment and `res` for the accumulated quotient.

## Control flow
The function first left-shifts `den` and `bit` until the denominator is aligned with the numerator or the chosen top-bit guard is reached. It then iterates back downward, subtracting aligned denominators that fit and recording the corresponding quotient bits. Once all quotient positions have been tested, it returns either the quotient or the remainder according to `modwanted`.

## Dependencies
The source is self-contained. Its main hidden dependency is the assumption that `unsigned long` is the intended carrier for SI-mode operations and that the literal top-bit guard `(1L << 31)` matches the operational width.

## Integration points
This is the arithmetic implementation that backs the thin wrappers in `udivmod.c`. Compiler-generated software division for SI-mode unsigned operations ultimately depends on this routine.

## Risks
Like the HI-mode version, there is no explicit zero-divisor check. A zero denominator devolves into shifting `bit` until it wraps, after which the function returns a non-signaled fallback result. The hard-coded `(1L << 31)` also encodes a 32-bit assumption inside a `long`-typed routine, so build configuration has to ensure that this file is only used where that mapping is correct.

## Test/build signals
The fixed 31-bit guard is the strongest build-time signal that this function is specialized for SI-mode semantics rather than for arbitrary `unsigned long` widths. There are no local assertions or target branches to catch a mismatched ABI automatically.
