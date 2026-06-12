# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vec-init-12.c

## Purpose
- constant and mixed-value vector initialization lowering coverage. It is compile-only and mainly guards instruction selection or vectorizer decisions. The primary oracle is regex matching over emitted function bodies.

## Important APIs/Data Structures
- Functions or generated entry points under test: s32_1, s32_2, s32_3, f32_1, f32_2, f32_3.
- Key intrinsics/builtins referenced directly: vcombine_s32, vcombine_f32.
- The test data structures are AArch64 NEON vector types such as float32x2_t, float32x4_t, int32x2_t, int32x4_t.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: s32_1, s32_2, s32_3, f32_1, f32_2, f32_3.
- Conditional checks appear 2 time(s), typically for early-break logic, lane validation, or abort-on-mismatch behavior.
- For compile-only cases, the effective control flow is secondary to the emitted body text matched by `check-function-bodies`.

## Dependencies
- Direct includes: arm_neon.h.
- DejaGnu harness directives constrain execution and options: dg-do compile; dg-options "-O".
- The test depends on GCC exposing the expected AArch64 NEON builtin types and intrinsic declarations from `arm_neon.h`.

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.

## Test/Build Signals
- Harness mode/options: dg-do compile; dg-options "-O".
- `check-function-bodies` validates whole emitted function bodies against embedded regex comments.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.
