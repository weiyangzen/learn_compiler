# Research: sources/gcc/libgcc/config/lm32/_udivsi3.c

## Purpose
This file wraps the shared LM32 unsigned division core with a divide-by-zero trap path and quotient-only return semantics.

## Important APIs/Data Structures
- The exported symbol is `__udivsi3(USItype a, USItype b)`.
- It delegates normal work to `__udivmodsi4(a, b, 0)`.
- Inline assembly touches `IE` and `EBA` CSRs to raise a target exception on division by zero.

## Control Flow
- The function first checks `b == 0` and, if true, redirects control into the LM32 exception vector after disabling interrupts in the expected way.
- For all non-zero divisors it simply returns the quotient from `__udivmodsi4` with `modwanted = 0`.

## Dependencies
- It depends on `libgcc_lm32.h`, `__udivmodsi4`, and LM32 CSR/exception conventions.
- The trap sequence is identical in structure to the signed division and modulus wrappers.

## Integration Points
- GCC lowers unsigned `/` expressions to this helper when an out-of-line runtime call is needed.
- The file provides the externally visible quotient API while centralizing the actual bitwise algorithm in `_udivmodsi4.c`.

## Risks
- The trap path is architecture-specific and easy to invalidate if CSR names, exception slot numbers, or interrupt semantics change.
- Because the implementation is a thin wrapper, most logic bugs will actually live in `__udivmodsi4`, but callers only see this symbol.

## Test/Build Signals
- Validation is mostly indirect through LM32 unsigned division tests and divide-by-zero trap tests.
- Successful builds require both the wrapper and the shared core symbol to resolve correctly in libgcc.
