# Research: sources/gcc/libgcc/config/lm32/_ashrsi3.S

## Purpose
This file is the LM32 software helper for 32-bit arithmetic right shift, preserving the sign bit across repeated one-bit shifts.

## Important APIs/Data Structures
- The exported symbol is `__ashrsi3`.
- Labels `__ashrsi3_31` through `__ashrsi3_0` provide the unrolled step ladder.
- Instruction `sri` is the core per-bit arithmetic right shift primitive used in the ladder.

## Control Flow
- The routine masks the count to five bits, computes a branch target into the unrolled ladder, and falls through the remaining `sri` steps.
- Counts of zero branch directly to the return label; larger counts enter higher in the ladder and execute one `sri` per remaining level.
- PIC and non-PIC paths differ only in how they materialize the base address of `__ashrsi3_0`.

## Dependencies
- It depends on LM32 register and ABI conventions identical to the other shift helpers.
- Assembler relocation support is required for the optional PIC path.

## Integration Points
- GCC uses this helper when signed right shifts must be emitted as libgcc calls on LM32.
- It complements `__ashlsi3` and `__lshrsi3`, giving the target runtime complete 32-bit shift coverage.

## Risks
- The semantics intentionally match LM32 hardware masking rather than attempting to detect out-of-range counts.
- A wrong choice between arithmetic and logical shift would cause sign-extension bugs across all generated signed right shifts.

## Test/Build Signals
- Build confidence comes from linking and running LM32 arithmetic tests that exercise signed right shifts.
- The routine is simple enough that regressions generally present as immediately visible wrong-sign results.
