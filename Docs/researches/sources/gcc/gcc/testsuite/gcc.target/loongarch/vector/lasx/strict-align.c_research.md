# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/strict-align.c

## Purpose
This compile-only test ensures that `-mstrict-align` blocks unsafe vectorized floating-point accesses under LASX. The intent is to prevent generation of vector add instructions that would imply misaligned assumptions.

## Important APIs/Data Structures
- Function `foo(float *restrict x, float *restrict y)` performs four scalar additions into `x`.
- There are no custom data structures; the signal is entirely in the generated assembly.

## Control Flow
- `foo` executes four straight-line scalar statements.
- Under aggressive optimization, GCC could combine them, but strict alignment should prevent the undesired vector form being checked here.

## Dependencies
- `dg-options "-Ofast -mstrict-align -mlasx"`.
- No special headers.

## Integration Points
- Validates interaction between alignment policy and LASX auto-vectorization/code generation.
- Serves as a negative test for an overly aggressive vectorizer/backend path.

## Risks
- It only forbids one visible symptom (`vfadd.s`); alternative problematic vector codegen might evade this exact check.
- Backend naming changes could require updating the scan pattern.

## Test/Build Signals
- `scan-assembler-not "vfadd.s"`.
- Compile-only test under `-Ofast`.
