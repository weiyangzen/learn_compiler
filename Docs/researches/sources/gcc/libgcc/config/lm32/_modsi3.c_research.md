# Research: sources/gcc/libgcc/config/lm32/_modsi3.c

## Purpose
This file implements signed 32-bit remainder for LM32, using either a hardware modulus instruction or the shared software unsigned divider to compute the remainder magnitude.

## Important APIs/Data Structures
- The exported routine is `__modsi3(SItype a, SItype b)`.
- It consumes `SItype`/`USItype` from `libgcc_lm32.h` and delegates to `__udivmodsi4(a, b, 1)` for the software path.
- Inline assembly reads `CFG` and can issue the hardware `modu` instruction.

## Control Flow
- Division by zero follows the same exception-vector handoff pattern as `__divsi3` and never returns normally.
- The code normalizes the dividend sign and remembers whether the final remainder must be negated; the divisor is only made positive for magnitude arithmetic.
- It chooses `modu` when the CPU advertises the divide/mod feature bit, otherwise it computes the remainder through `__udivmodsi4` with `modwanted = 1`.
- The last branch reapplies the original dividend sign so the result follows C remainder semantics.

## Dependencies
- It depends on `libgcc_lm32.h`, `__udivmodsi4`, LM32 CSR conventions, and the target exception-vector layout.
- The hardware fast path depends on the optional divide/mod feature in `CFG` and the `modu` instruction encoding.

## Integration Points
- GCC lowers signed `%` expressions to this helper on LM32 when it cannot keep the operation inline.
- The file shares the trap discipline and software arithmetic substrate used by the rest of the LM32 libgcc integer runtime.

## Risks
- As with `__divsi3`, negating the most negative signed integer is a delicate edge case that relies on target assumptions and testing.
- Remainder sign rules are easy to regress because the divisor sign is discarded while the dividend sign is preserved at the end.

## Test/Build Signals
- No direct tests live here; validation comes from LM32 arithmetic regressions and hardware-vs-software divide feature coverage.
- Successful builds on configurations both with and without `modu` support are the main structural signal that the dispatch logic still fits the target.
