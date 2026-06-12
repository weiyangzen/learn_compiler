# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vector_intrinsics.c

## Purpose
- NEON intrinsic lowering/code-generation coverage. It is compile-only and mainly guards instruction selection or vectorizer decisions. The test also inspects final assembly for specific AArch64 mnemonics.

## Important APIs/Data Structures
- Functions or generated entry points under test: test_vmax_f32, test_vmax_s8, test_vmax_u8, test_vmax_s16, test_vmax_u16, test_vmax_s32, test_vmax_u32, test_vmaxq_f32, test_vmaxq_f64, test_vmaxq_s8, test_vmaxq_u8, test_vmaxq_s16.
- Key intrinsics/builtins referenced directly: vmax_f32, vmax_s8, vmax_u8, vmax_s16, vmax_u16, vmax_s32, vmax_u32, vmaxq_f32, vmaxq_f64, vmaxq_s8, vmaxq_u8, vmaxq_s16, vmaxq_u16, vmaxq_s32.
- Assembler patterns/oracles: \\tfmax\\tv\[0-9\]+\.2s, v\[0-9\].2s, v\[0-9\].2s; \\tsmax\\tv\[0-9\]+\.8b, v\[0-9\].8b, v\[0-9\].8b; \\tumax\\tv\[0-9\]+\.8b, v\[0-9\].8b, v\[0-9\].8b; \\tsmax\\tv\[0-9\]+\.4h, v\[0-9\].4h, v\[0-9\].4h; \\tumax\\tv\[0-9\]+\.4h, v\[0-9\].4h, v\[0-9\].4h; \\tfmax\\tv\[0-9\]+\.2s, v\[0-9\].2s, v\[0-9\].2s (expected 1x); \\tsmax\\tv\[0-9\]+\.8b, v\[0-9\].8b, v\[0-9\].8b (expected 1x); \\tumax\\tv\[0-9\]+\.8b, v\[0-9\].8b, v\[0-9\].8b (expected 1x); \\tsmax\\tv\[0-9\]+\.4h, v\[0-9\].4h, v\[0-9\].4h (expected 1x); \\tumax\\tv\[0-9\]+\.4h, v\[0-9\].4h, v\[0-9\].4h (expected 1x).
- The test data structures are AArch64 NEON vector types such as float32x2_t, float32x4_t, float64x2_t, int16x4_t, int16x8_t, int32x2_t, int32x4_t, int64x2_t, int8x16_t, int8x8_t.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: test_vmax_f32, test_vmax_s8, test_vmax_u8, test_vmax_s16, test_vmax_u16, test_vmax_s32, test_vmax_u32, test_vmaxq_f32.

## Dependencies
- Direct includes: arm_neon.h.
- DejaGnu harness directives constrain execution and options: dg-do compile; dg-options "-O2".
- The test depends on GCC exposing the expected AArch64 NEON builtin types and intrinsic declarations from `arm_neon.h`.

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.

## Test/Build Signals
- Harness mode/options: dg-do compile; dg-options "-O2".
- Counted assembler expectations: `\\tfmax\\tv\[0-9\]+\.2s, v\[0-9\].2s, v\[0-9\].2s` x1; `\\tsmax\\tv\[0-9\]+\.8b, v\[0-9\].8b, v\[0-9\].8b` x1; `\\tumax\\tv\[0-9\]+\.8b, v\[0-9\].8b, v\[0-9\].8b` x1; `\\tsmax\\tv\[0-9\]+\.4h, v\[0-9\].4h, v\[0-9\].4h` x1; `\\tumax\\tv\[0-9\]+\.4h, v\[0-9\].4h, v\[0-9\].4h` x1; `\\tsmax\\tv\[0-9\]+\.2s, v\[0-9\].2s, v\[0-9\].2s` x1.
- Assembler/body expectations: `\\tfmax\\tv\[0-9\]+\.2s, v\[0-9\].2s, v\[0-9\].2s`; `\\tsmax\\tv\[0-9\]+\.8b, v\[0-9\].8b, v\[0-9\].8b`; `\\tumax\\tv\[0-9\]+\.8b, v\[0-9\].8b, v\[0-9\].8b`; `\\tsmax\\tv\[0-9\]+\.4h, v\[0-9\].4h, v\[0-9\].4h`; `\\tumax\\tv\[0-9\]+\.4h, v\[0-9\].4h, v\[0-9\].4h`; `\\tsmax\\tv\[0-9\]+\.2s, v\[0-9\].2s, v\[0-9\].2s`.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.
