# Research: sources/gcc/gcc/testsuite/gcc.target/arm/neon-compare-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/neon-compare-3.c` is a GCC testsuite source that exercises Arm NEON handling through none under `compile` harness modes.

## Important APIs/data structures
Key headers are none. primary vector or predicate types include none. the file directly exercises intrinsics or helpers such as vector_size. compiler builtins used directly include __builtin_isgreaterequal, __builtin_isgreater, __builtin_islessequal, __builtin_isless. local macro parameters are ult, ule, ugt, uge, COMPARE. observable global data includes x, a, b.

## Control flow
Each top-level function in the file (none) is intentionally small: it forwards arguments to a single intrinsic or builtin form so the backend emits a predictable instruction sequence for the surrounding regex checks.

## Dependencies
The test depends on DejaGnu effective-target gates arm_neon_ok, compile options "-O1 -ftree-vectorize -funsafe-math-optimizations", and headers/helpers none. Those dependencies ensure the file is only compiled or run when the selected GCC configuration exposes Arm NEON support.

## Integration points
The file integrates with the GCC target testsuite through DejaGnu `dg-*` directives, target option fragments, and final scan checks. Additional `scan-assembler*` directives connect the source to post-compilation assembly inspection, often to reject `__ARM_undef` or count a specific opcode.

## Risks
The main maintenance risk is brittleness in the expected assembly text: backend scheduling, register allocation, or mnemonic spelling changes can break the regex without changing semantics.

## Test/build signals
Build/run mode is `compile` with effective-target gates arm_neon_ok and option fragments arm_neon, "-O1 -ftree-vectorize -funsafe-math-optimizations". Post-build signals are counts of `check-function-bodies=0`, `scan-assembler=6`, `scan-assembler-times=6`, `scan-assembler-not=0`, and diagnostics `dg-error=0`, `dg-warning=0`.
