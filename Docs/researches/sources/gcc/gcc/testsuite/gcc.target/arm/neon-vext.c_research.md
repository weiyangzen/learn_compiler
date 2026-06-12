# Research: sources/gcc/gcc/testsuite/gcc.target/arm/neon-vext.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/neon-vext.c` is a GCC testsuite source that exercises Arm NEON handling through tst_vext_u8, tst_vext_u8_rotate, tst_vext_u16, tst_vext_u16_rotate, and 10 more under `compile` harness modes.

## Important APIs/data structures
Key headers are <arm_neon.h>. primary vector or predicate types include uint8x8_t, uint16x4_t, uint32x2_t, uint8x16_t, uint16x8_t, uint32x4_t, uint64x2_t. the file directly exercises intrinsics or helpers such as none. compiler builtins used directly include __builtin_shuffle.

## Control flow
Each top-level function in the file (tst_vext_u8, tst_vext_u8_rotate, tst_vext_u16, tst_vext_u16_rotate, tst_vext_u32, tst_vext_u32_rotate, tst_vextq_u8, tst_vextq_u8_rotate, tst_vextq_u16, tst_vextq_u16_rotate, and 4 more) is intentionally small: it forwards arguments to a single intrinsic or builtin form so the backend emits a predictable instruction sequence for the surrounding regex checks.

## Dependencies
The test depends on DejaGnu effective-target gates arm_neon_ok, arm_little_endian, compile options "-O2", and headers/helpers <arm_neon.h>. Those dependencies ensure the file is only compiled or run when the selected GCC configuration exposes Arm NEON support.

## Integration points
The file integrates with the GCC target testsuite through DejaGnu `dg-*` directives, target option fragments, and final scan checks. Additional `scan-assembler*` directives connect the source to post-compilation assembly inspection, often to reject `__ARM_undef` or count a specific opcode.

## Risks
The main maintenance risk is brittleness in the expected assembly text: backend scheduling, register allocation, or mnemonic spelling changes can break the regex without changing semantics.

## Test/build signals
Build/run mode is `compile` with effective-target gates arm_neon_ok, arm_little_endian and option fragments arm_neon, "-O2". Post-build signals are counts of `check-function-bodies=0`, `scan-assembler=5`, `scan-assembler-times=5`, `scan-assembler-not=0`, and diagnostics `dg-error=0`, `dg-warning=0`.
