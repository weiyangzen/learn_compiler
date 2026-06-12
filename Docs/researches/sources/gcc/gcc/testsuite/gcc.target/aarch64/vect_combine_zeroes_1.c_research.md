# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect_combine_zeroes_1.c

## Purpose
- intrinsic-specific vector operation coverage. The test also inspects final assembly for specific AArch64 mnemonics.

## Important APIs/Data Structures
- Functions or generated entry points under test: foo, bar.
- Key intrinsics/builtins referenced directly: vcreate_s32, vcombine_s32.
- Assembler patterns/oracles: mov\tv\[0-9\]+.8b, v\[0-9\]+.8b.
- The test data structures are AArch64 NEON vector types such as int32x2_t, int32x4_t.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: foo, bar.

## Dependencies
- Direct includes: arm_neon.h.
- DejaGnu harness directives constrain execution and options: dg-options "-O2 --save-temps".
- The test depends on GCC exposing the expected AArch64 NEON builtin types and intrinsic declarations from `arm_neon.h`.

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.

## Test/Build Signals
- Harness mode/options: dg-options "-O2 --save-temps".
- Assembler/body expectations: `mov\tv\[0-9\]+.8b, v\[0-9\]+.8b`.
- Negative codegen checks: `mov\tv\[0-9\]+.8b, v\[0-9\]+.8b` must not appear.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.
