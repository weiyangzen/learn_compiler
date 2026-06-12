# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vdup_n_3.c

## Purpose
- AArch64 Advanced SIMD scalar-to-vector duplication intrinsic coverage. It is compile-only and mainly guards instruction selection or vectorizer decisions. The test also inspects final assembly for specific AArch64 mnemonics.

## Important APIs/Data Structures
- Functions or generated entry points under test: f, __builtin_shuffle, f1.
- Key intrinsics/builtins referenced directly: vector_size, __builtin_shuffle.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: f, __builtin_shuffle, f1.

## Dependencies
- DejaGnu harness directives constrain execution and options: dg-do compile; dg-options "-O2".

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.

## Test/Build Signals
- Harness mode/options: dg-do compile; dg-options "-O2".
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.
