# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-recip.c

## Purpose
This test checks that divisions of the form `1/x` are recognized as reciprocal operations and lowered directly to LASX reciprocal instructions for both float and double vectors.

## Important APIs/Data Structures
- Float arrays `a[8]`, `b[8]` and double arrays `da[4]`, `db[4]`.
- `foo1()` computes float reciprocals.
- `foo2()` computes double reciprocals.
- Assembly expectations require `xvfrecip.s` and `xvfrecip.d`, and reject `xvfdiv.s` and `xvfdiv.d`.

## Control Flow
Each function is a simple counted loop sized to one 256-bit vector. The important control path is optimization recognition that `1 / b[i]` and `1 / db[i]` can map to dedicated reciprocal instructions.

## Dependencies
- `-O2 -mlasx -fno-vect-cost-model`.
- LASX reciprocal instruction support in the backend.
- GCC vectorizer and simplifier.

## Integration Points
- Links canonical algebraic form recognition in the middle end with LoongArch-specific reciprocal opcodes.
- Covers both single- and double-precision variants in one file.

## Risks
- Instruction presence does not guarantee best possible scheduling or refinement strategy.
- The forced vectorization-friendly shape may not cover more complex reciprocal idioms.

## Test/Build Signals
- Positive assembler signals: `xvfrecip.s` and `xvfrecip.d`.
- Negative signals: `xvfdiv.s` and `xvfdiv.d` must not appear.
