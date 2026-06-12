# Research: sources/gcc/libgcc/config/lm32/_mulsi3.c

## Purpose
This file provides a pure-software 32-bit multiply for LM32 using the classic shift-and-add algorithm.

## Important APIs/Data Structures
- The exported routine is `__mulsi3(USItype a, USItype b)`.
- `USItype` from `libgcc_lm32.h` is the only real data type the function depends on.

## Control Flow
- The function returns early on `a == 0`, leaving the accumulator untouched for the common zero case.
- Otherwise it loops while `b` is non-zero, adding the current `a` into `result` when the low bit of `b` is set, then shifting `a` left and `b` right.
- The loop terminates when all multiplier bits have been consumed.

## Dependencies
- The only source dependency is `libgcc_lm32.h` for type definitions.
- The algorithm assumes normal two's-complement wraparound in the unsigned domain.

## Integration Points
- GCC can emit `__mulsi3` for targets or configurations that do not use a dedicated hardware multiply instruction.
- The routine is a foundational libgcc helper reused by arbitrary generated integer multiplication code on LM32.

## Risks
- The implementation is simple but slow for dense multipliers because it iterates once per bit of `b`.
- Because it operates in the unsigned domain, signed multiply behavior relies on caller conventions or frontend lowering choices rather than on explicit sign handling in this file.

## Test/Build Signals
- The build signal is straightforward: any LM32 configuration needing software multiply must be able to link this symbol.
- Runtime arithmetic tests that multiply zero, sparse bit patterns, and overflow cases are the practical validation points.
