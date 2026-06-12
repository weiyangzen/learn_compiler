# Research: sources/gcc/libgcc/config/lm32/_divsi3.c

## Purpose
This C file implements signed 32-bit division for LM32, mixing a tiny constant lookup table, direct hardware division when available, and a software unsigned divider fallback.

## Important APIs/Data Structures
- The exported function is `__divsi3(SItype a, SItype b)`.
- Static table `__divsi3_table` precomputes results for very small non-negative operands packed as `(a << 4) + b`.
- The file uses `SItype`/`USItype` from `libgcc_lm32.h` and invokes `__udivmodsi4` for the software quotient path.
- Inline assembly reads `CFG`, `IE`, and `EBA` CSRs and can issue the `divu` instruction on hardware that advertises divide support.

## Control Flow
- The first branch handles division by zero by disabling interrupts, redirecting execution to the LM32 exception vector, and marking the path unreachable in C.
- If both operands fit the table constraint, the helper returns a precomputed small quotient without entering the general algorithm.
- Otherwise it normalizes the operand signs, checks the `CFG` CSR for hardware divide support, and chooses either `divu` or the software `__udivmodsi4` quotient path.
- A final sign fix-up negates the quotient when exactly one input was negative.

## Dependencies
- The implementation depends on `libgcc_lm32.h` type/prototype definitions and on `__udivmodsi4` for software division.
- It also depends on LM32 CSR names, exception-vector layout, and the optional hardware divide bit in `CFG`.

## Integration Points
- This is the signed division entry point GCC lowers to for LM32 integer `/` when inline machine instructions are unavailable or unsuitable.
- Its exception path integrates with the target's trap/exception model rather than trying to synthesize a C-level error.
- The table fast path reduces overhead for very small constant-like cases without needing separate compiler patterning.

## Risks
- The code negates signed integers directly, so the `INT_MIN` case is architecture- and compiler-assumption-sensitive and deserves target regression coverage.
- The divide-by-zero path is nonportable by design and depends on exact LM32 exception-vector conventions.
- The small table only works when the combined `(a | b)` test guarantees both values are tiny and non-negative; future edits to that gate would be easy to get wrong.

## Test/Build Signals
- There are no file-local tests; coverage comes from LM32 runtime arithmetic tests and successful execution of division-heavy generated code.
- Compilation on cores with and without hardware divide support exercises both major backend paths.
- Any CSR naming or trap-sequence drift would fail either at build time or as immediate runtime exceptions on divide-by-zero tests.
