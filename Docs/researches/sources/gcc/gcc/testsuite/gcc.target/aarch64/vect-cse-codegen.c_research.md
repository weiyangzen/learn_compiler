# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect-cse-codegen.c

## Purpose
- vector common-subexpression and code-generation stability coverage. It is compile-only and mainly guards instruction selection or vectorizer decisions. The primary oracle is regex matching over emitted function bodies.

## Important APIs/Data Structures
- Functions or generated entry points under test: test1, test2, test3, test4.
- Key intrinsics/builtins referenced directly: vld1q_u64, vaddq_u64, vdupq_n_u64, vgetq_lane_u64, vld1q_u32, vaddq_u32, vshrq_n_u8, vdupq_n_p64, vmull_p64, vgetq_lane_p64, vmull_high_p64, vtrn2_u8, vget_lane_u16.
- The test data structures are AArch64 NEON vector types such as poly64x2_t, uint16x4_t, uint32x4_t, uint64x2_t, uint8x16_t, uint8x8_t.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: test1, test2, test3, test4.
- For compile-only cases, the effective control flow is secondary to the emitted body text matched by `check-function-bodies`.

## Dependencies
- Direct includes: arm_neon.h.
- DejaGnu harness directives constrain execution and options: dg-additional-options "-O3 -march=armv8.2-a+crypto -fno-schedule-insns -fno-schedule-insns2 -mcmodel=small".
- The test depends on GCC exposing the expected AArch64 NEON builtin types and intrinsic declarations from `arm_neon.h`.

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.

## Test/Build Signals
- Harness mode/options: dg-additional-options "-O3 -march=armv8.2-a+crypto -fno-schedule-insns -fno-schedule-insns2 -mcmodel=small".
- `check-function-bodies` validates whole emitted function bodies against embedded regex comments.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.
