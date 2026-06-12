# Research: sources/gcc/libgcc/config/lm32/_umodsi3.c

## Purpose
This wrapper exposes LM32 unsigned remainder by pairing the target-specific divide-by-zero trap path with the shared `__udivmodsi4` software core.

## Important APIs/Data Structures
- The exported function is `__umodsi3(USItype a, USItype b)`.
- It reuses `__udivmodsi4(a, b, 1)` for the actual remainder computation.
- The zero-divisor handling path uses inline CSR access exactly like the LM32 division wrappers.

## Control Flow
- A zero divisor triggers the exception-vector handoff and never returns through the normal C path.
- Otherwise the function calls `__udivmodsi4` with `modwanted = 1` and returns the resulting remainder directly.

## Dependencies
- Dependencies match `__udivsi3`: `libgcc_lm32.h`, `__udivmodsi4`, and LM32 CSR/exception conventions.
- The implementation relies on the shared core to define remainder semantics consistently across wrappers.

## Integration Points
- This is the out-of-line target helper for unsigned `%` on LM32.
- It keeps the target runtime layered: wrapper-level exception policy here, arithmetic algorithm in `_udivmodsi4.c`.

## Risks
- Any mismatch between wrapper behavior and `__udivmodsi4` assumptions about prevalidated divisors will show up as hard runtime failures.
- Because the function is tiny, maintenance risk is concentrated in the repeated inline exception sequence rather than in arithmetic logic.

## Test/Build Signals
- The main signals are correct linkage of LM32 unsigned remainder code and passing divide-by-zero exception tests.
- Coverage should include remainder-only cases where quotient truncation details still matter to the residual value.
