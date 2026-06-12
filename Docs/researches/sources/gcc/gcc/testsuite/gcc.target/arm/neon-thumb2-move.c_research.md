# Research: sources/gcc/gcc/testsuite/gcc.target/arm/neon-thumb2-move.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/neon-thumb2-move.c` is a GCC testsuite source that exercises Arm NEON handling through none under `compile` harness modes.

## Important APIs/data structures
Key headers are <arm_neon.h>, <stddef.h>. primary vector or predicate types include uintptr_t, uint32_t, uint8x16_t. the file directly exercises intrinsics or helpers such as vdupq_n_u8. compiler builtins used directly include __builtin_expect. observable global data includes C, LENGTH, DST, DST0.

## Control flow
Each top-level function in the file (none) is intentionally small: it forwards arguments to a single intrinsic or builtin form so the backend emits a predictable instruction sequence for the surrounding regex checks.

## Dependencies
The test depends on DejaGnu effective-target gates arm_neon_ok, arm_thumb2_ok, compile options "-O2 -mthumb -std=c17", and headers/helpers <arm_neon.h>, <stddef.h>. Those dependencies ensure the file is only compiled or run when the selected GCC configuration exposes Arm NEON support.

## Integration points
The file integrates with the GCC target testsuite through DejaGnu `dg-*` directives, target option fragments, and final scan checks.

## Risks
The main maintenance risk is brittleness in the expected assembly text: backend scheduling, register allocation, or mnemonic spelling changes can break the regex without changing semantics.

## Test/build signals
Build/run mode is `compile` with effective-target gates arm_neon_ok, arm_thumb2_ok and option fragments arm_neon, "-O2 -mthumb -std=c17". Post-build signals are counts of `check-function-bodies=0`, `scan-assembler=0`, `scan-assembler-times=0`, `scan-assembler-not=0`, and diagnostics `dg-error=0`, `dg-warning=0`.
