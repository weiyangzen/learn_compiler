# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vec-init-single-const-2.c

## Purpose
- single-scalar-plus-constant vector initializer lowering coverage. It is compile-only and mainly guards instruction selection or vectorizer decisions. The test also inspects final assembly for specific AArch64 mnemonics.

## Important APIs/Data Structures
- Functions or generated entry points under test: f_s8, f_s16, f_s32.
- Vector data structures are explicit GNU vector/NEON types such as int8x16_t, int16x8_t, int32x4_t.
- The test data structures are AArch64 NEON vector types such as int16x8_t, int32x4_t, int8x16_t.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: f_s8, f_s16, f_s32.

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
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.
