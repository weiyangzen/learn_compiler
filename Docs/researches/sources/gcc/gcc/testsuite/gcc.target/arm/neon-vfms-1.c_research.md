# Research: sources/gcc/gcc/testsuite/gcc.target/arm/neon-vfms-1.c

## Purpose
Verify that VFMS is used. In practice, `sources/gcc/gcc/testsuite/gcc.target/arm/neon-vfms-1.c` is a GCC testsuite case for Arm NEON code generation, lowering, or execution behavior.

## Important APIs/data structures
Key headers are none. primary vector or predicate types include none. the file directly exercises intrinsics or helpers such as none. observable global data includes i.

## Control flow
Each top-level function in the file (f1) is intentionally small: it forwards arguments to a single intrinsic or builtin form so the backend emits a predictable instruction sequence for the surrounding regex checks.

## Dependencies
The test depends on DejaGnu effective-target gates arm_neonv2_ok, compile options "-O2 -ftree-vectorize -ffast-math", and headers/helpers none. Those dependencies ensure the file is only compiled or run when the selected GCC configuration exposes Arm NEON support.

## Integration points
The file integrates with the GCC target testsuite through DejaGnu `dg-*` directives, target option fragments, and final scan checks. Additional `scan-assembler*` directives connect the source to post-compilation assembly inspection, often to reject `__ARM_undef` or count a specific opcode.

## Risks
The main maintenance risk is brittleness in the expected assembly text: backend scheduling, register allocation, or mnemonic spelling changes can break the regex without changing semantics.

## Test/build signals
Build/run mode is `compile` with effective-target gates arm_neonv2_ok and option fragments arm_neonv2, "-O2 -ftree-vectorize -ffast-math". Post-build signals are counts of `check-function-bodies=0`, `scan-assembler=1`, `scan-assembler-times=0`, `scan-assembler-not=0`, and diagnostics `dg-error=0`, `dg-warning=0`.
