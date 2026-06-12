# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cond_op_fma_double-2.c

## Purpose
This file is part of the i386 FMA/FMA4 regression suite. It uses runtime checks to verify that fused multiply-add style intrinsics, scalar expressions, or shared test data map to the expected x86 behavior.

## Important APIs/Data Structures
- Functions defined: `test_256`, `test_128`
- Relevant attributes: `noipa,optimize ("O2"`
- Preprocessor surface: `AVX512VL`, `CHECK`, `FMA3_O2`, `FMAZ_O2`, `FMA1_O2`
- Key data structures: arrays `a[i]`
- Included files: `cond_op_fma_double-1.c`

## Control Flow
The translation unit defines multiple small helpers `test_256`, `test_128`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Headers/templates: `cond_op_fma_double-1.c`
- Compiler options: `-O2 -mavx512vl -mprefer-vector-width=256`
- Target gating: `/* { dg-require-effective-target avx512vl } */`
- Key macros/config: `AVX512VL`, `CHECK`, `FMA3_O2`, `FMAZ_O2`, `FMA1_O2`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- The file integrates with a shared source template, so behavior changes can come from either this wrapper or the included implementation fragment.

## Risks
- Runtime outcomes may depend on host CPU feature availability, library behavior, or floating-point environment details when the test is executed natively.
- Most semantics live in an included shared source file, so this wrapper can be misleading if read without the configured template context.

## Test/Build Signals
- Harness mode: `run`
- Primary options: `-O2 -mavx512vl -mprefer-vector-width=256`
- Effective-target requirements: `/* { dg-require-effective-target avx512vl } */`
