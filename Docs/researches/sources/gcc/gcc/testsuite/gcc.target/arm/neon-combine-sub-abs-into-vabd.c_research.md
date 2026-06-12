# Research: sources/gcc/gcc/testsuite/gcc.target/arm/neon-combine-sub-abs-into-vabd.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/neon-combine-sub-abs-into-vabd.c` is a GCC testsuite source that exercises Arm NEON handling through f_sub_abs_to_vabd_32 under `compile` harness modes.

## Important APIs/data structures
Key headers are <arm_neon.h>. primary vector or predicate types include float32x2_t. the file directly exercises intrinsics or helpers such as vsub_f32, vabs_f32. observable global data includes res.

## Control flow
Each top-level function in the file (f_sub_abs_to_vabd_32) is intentionally small: it forwards arguments to a single intrinsic or builtin form so the backend emits a predictable instruction sequence for the surrounding regex checks.

## Dependencies
The test depends on DejaGnu effective-target gates arm_neon_ok, compile options "-O2 -funsafe-math-optimizations", and headers/helpers <arm_neon.h>. Those dependencies ensure the file is only compiled or run when the selected GCC configuration exposes Arm NEON support.

## Integration points
The file integrates with the GCC target testsuite through DejaGnu `dg-*` directives, target option fragments, and final scan checks. Additional `scan-assembler*` directives connect the source to post-compilation assembly inspection, often to reject `__ARM_undef` or count a specific opcode.

## Risks
The main maintenance risk is brittleness in the expected assembly text: backend scheduling, register allocation, or mnemonic spelling changes can break the regex without changing semantics.

## Test/build signals
Build/run mode is `compile` with effective-target gates arm_neon_ok and option fragments arm_neon, "-O2 -funsafe-math-optimizations". Post-build signals are counts of `check-function-bodies=0`, `scan-assembler=1`, `scan-assembler-times=0`, `scan-assembler-not=0`, and diagnostics `dg-error=0`, `dg-warning=0`.
