# Research: sources/gcc/libgcc/config/lm32/_ashlsi3.S

## Purpose
This assembly file provides LM32's software helper for 32-bit arithmetic left shift when GCC cannot inline the operation directly.

## Important APIs/Data Structures
- The exported symbol is `__ashlsi3`.
- The unrolled labels `__ashlsi3_31` through `__ashlsi3_0` form a jump table implemented as straight-line code.
- PIC and non-PIC address setup paths choose between a GOT load and `mvhi`/`ori` relocation pairs.

## Control Flow
- The routine masks the shift count to five bits because the hardware shifter semantics only observe that range.
- It computes an address offset into the unrolled label ladder, branches into the correct entry point, and then repeatedly doubles `r1` with `add r1, r1, r1` until the fall-through reaches `ret`.
- A zero count lands directly on `__ashlsi3_0`, so no extra conditional branch is needed for the common fast path.

## Dependencies
- The file depends on LM32 calling convention expectations that input value is in `r1`, count in `r2`, and result returns in `r1`.
- It also depends on assembler support for LM32 GOT relocations under `__PIC__`.

## Integration Points
- GCC emits `__ashlsi3` for left-shift expressions on LM32 configurations lacking a direct libgcc-free lowering.
- The helper is part of the small target runtime arithmetic set that lets generated code stay simple while keeping code size predictable.

## Risks
- The implementation deliberately mirrors hardware masking behavior, so callers expecting C's undefined behavior for large counts to trap or behave differently will not get that.
- Any calling-convention mismatch or relocation issue would break every generated left-shift helper call for the target.

## Test/Build Signals
- There are no local tests; the main signal is successful linking of LM32 code that uses 32-bit left shifts.
- The code is tiny and deterministic, so failures usually show up as obvious arithmetic regressions in target runtime tests.
