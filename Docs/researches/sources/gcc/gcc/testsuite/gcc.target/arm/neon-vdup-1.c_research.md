# Research: sources/gcc/gcc/testsuite/gcc.target/arm/neon-vdup-1.c

## Purpose
Test the optimization of `vdupq_n_f32' ARM Neon intrinsic. In practice, `sources/gcc/gcc/testsuite/gcc.target/arm/neon-vdup-1.c` is a GCC testsuite case for Arm NEON code generation, lowering, or execution behavior.

## Important APIs/data structures
Key headers are <arm_neon.h>. primary vector or predicate types include float32x4_t, out_float32x4_t. the file directly exercises intrinsics or helpers such as vdupq_n_f32. observable global data includes out_float32x4_t.

## Control flow
Each top-level function in the file (test_vdupq_nf32) is intentionally small: it forwards arguments to a single intrinsic or builtin form so the backend emits a predictable instruction sequence for the surrounding regex checks.

## Dependencies
The test depends on DejaGnu effective-target gates arm_neon_ok, compile options "-O2", and headers/helpers <arm_neon.h>. Those dependencies ensure the file is only compiled or run when the selected GCC configuration exposes Arm NEON support.

## Integration points
The file integrates with the GCC target testsuite through DejaGnu `dg-*` directives, target option fragments, and final scan checks. Additional `scan-assembler*` directives connect the source to post-compilation assembly inspection, often to reject `__ARM_undef` or count a specific opcode.

## Risks
The main maintenance risk is brittleness in the expected assembly text: backend scheduling, register allocation, or mnemonic spelling changes can break the regex without changing semantics.

## Test/build signals
Build/run mode is `compile` with effective-target gates arm_neon_ok and option fragments arm_neon, "-O2". Post-build signals are counts of `check-function-bodies=0`, `scan-assembler=1`, `scan-assembler-times=0`, `scan-assembler-not=0`, and diagnostics `dg-error=0`, `dg-warning=0`.
