# Research: sources/gcc/gcc/testsuite/gcc.target/arm/neon-modes-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/neon-modes-2.c` is a GCC testsuite source that exercises Arm NEON handling through bar under `compile` harness modes.

## Important APIs/data structures
Key headers are "arm_neon.h". primary vector or predicate types include uint32_t, uint32x2x3_t. the file directly exercises intrinsics or helpers such as vld3_u32, vld3_lane_u32, vst3_u32. compiler builtins used directly include __builtin_alloca. local macro parameters are SETUP, MODIFY, STORE, MANY. observable global data includes z.

## Control flow
Each top-level function in the file (bar) is intentionally small: it forwards arguments to a single intrinsic or builtin form so the backend emits a predictable instruction sequence for the surrounding regex checks.

## Dependencies
The test depends on DejaGnu effective-target gates arm_neon_ok, compile options "-O1", and headers/helpers "arm_neon.h". Those dependencies ensure the file is only compiled or run when the selected GCC configuration exposes Arm NEON support.

## Integration points
The file integrates with the GCC target testsuite through DejaGnu `dg-*` directives, target option fragments, and final scan checks.

## Risks
The main maintenance risk is brittleness in the expected assembly text: backend scheduling, register allocation, or mnemonic spelling changes can break the regex without changing semantics.

## Test/build signals
Build/run mode is `compile` with effective-target gates arm_neon_ok and option fragments arm_neon, "-O1". Post-build signals are counts of `check-function-bodies=0`, `scan-assembler=0`, `scan-assembler-times=0`, `scan-assembler-not=0`, and diagnostics `dg-error=0`, `dg-warning=0`.
