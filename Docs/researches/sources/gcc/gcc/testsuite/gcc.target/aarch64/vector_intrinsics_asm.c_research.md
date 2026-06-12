# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vector_intrinsics_asm.c

## Purpose
- NEON intrinsic lowering/code-generation coverage. It is compile-only and mainly guards instruction selection or vectorizer decisions. The primary oracle is regex matching over emitted function bodies.

## Important APIs/Data Structures
- Functions or generated entry points under test: test_vadd_s8, test_vadd_s16, test_vadd_s32, test_vaddq_s8, test_vaddq_s16, test_vaddq_s32, test_vaddq_s64, test_vaddd_s64, test_vaddl_s8, test_vaddlq_s8, test_vaddl_s16, test_vaddlq_s16.
- Key intrinsics/builtins referenced directly: vpadd_s8, vpadd_s16, vpadd_s32, vpaddq_s8, vpaddq_s16, vpaddq_s32, vpaddq_s64, vpaddd_s64, vpaddl_s8, vpaddlq_s8, vpaddl_s16, vpaddlq_s16, vpaddl_s32, vpaddlq_s32.
- The test data structures are AArch64 NEON vector types such as float32x2_t, float32x4_t, float64x2_t, int16x4_t, int16x8_t, int32x2_t, int32x4_t, int64x1_t, int64x2_t, int8x16_t.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: test_vadd_s8, test_vadd_s16, test_vadd_s32, test_vaddq_s8, test_vaddq_s16, test_vaddq_s32, test_vaddq_s64, test_vaddd_s64.
- For compile-only cases, the effective control flow is secondary to the emitted body text matched by `check-function-bodies`.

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
- `check-function-bodies` validates whole emitted function bodies against embedded regex comments.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.
