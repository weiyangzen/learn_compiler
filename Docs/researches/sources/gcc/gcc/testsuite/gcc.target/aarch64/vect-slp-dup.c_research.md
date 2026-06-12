# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect-slp-dup.c

## Purpose
- SLP vectorization pattern coverage. It is compile-only and mainly guards instruction selection or vectorizer decisions. The test also inspects final assembly for specific AArch64 mnemonics.

## Important APIs/Data Structures
- Functions or generated entry points under test: foo.
- Assembler patterns/oracles: dup\tv\[0-9\]+.2d, v\[0-9\]+.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: foo.
- The source contains 1 explicit loop(s), which are the vectorizer or runtime-check focal point.

## Dependencies
- DejaGnu harness directives constrain execution and options: dg-do compile; dg-options "-O3 -ftree-vectorize -fno-vect-cost-model".

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.

## Test/Build Signals
- Harness mode/options: dg-do compile; dg-options "-O3 -ftree-vectorize -fno-vect-cost-model".
- Assembler/body expectations: `dup\tv\[0-9\]+.2d, v\[0-9\]+`.
- Negative codegen checks: `dup\tv\[0-9\]+.2d, v\[0-9\]+` must not appear.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.
