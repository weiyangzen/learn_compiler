# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vec-init-single-const-be.c

## Purpose
- single-scalar-plus-constant vector initializer lowering coverage. It is compile-only and mainly guards instruction selection or vectorizer decisions. The primary oracle is regex matching over emitted function bodies.

## Important APIs/Data Structures
- Functions or generated entry points under test: f_s8, f_s16, f_s32, f_s64.
- Vector data structures are explicit GNU vector/NEON types such as int8x16_t, int16x8_t, int32x4_t, int64x2_t.
- The test data structures are AArch64 NEON vector types such as int16x8_t, int32x4_t, int64x2_t, int8x16_t.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: f_s8, f_s16, f_s32, f_s64.
- For compile-only cases, the effective control flow is secondary to the emitted body text matched by `check-function-bodies`.

## Dependencies
- Direct includes: arm_neon.h.
- DejaGnu harness directives constrain execution and options: dg-do compile; dg-options "-O2 -fno-schedule-insns -fno-schedule-insns2".
- The test depends on GCC exposing the expected AArch64 NEON builtin types and intrinsic declarations from `arm_neon.h`.

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.

## Test/Build Signals
- Harness mode/options: dg-do compile; dg-options "-O2 -fno-schedule-insns -fno-schedule-insns2".
- `check-function-bodies` validates whole emitted function bodies against embedded regex comments.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.
