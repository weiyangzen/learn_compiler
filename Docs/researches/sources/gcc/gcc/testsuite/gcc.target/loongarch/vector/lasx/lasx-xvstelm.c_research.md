# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvstelm.c

## Purpose
This file is a compile-only vectorization test, not a runtime intrinsic test. Its purpose is to ensure GCC’s optimizer and LoongArch LASX backend recognize a strided floating-point loop and lower it into code that emits the `xvstelm.w` instruction eight times.

## Important APIs/Data Structures
- Global arrays `float a[LEN], b[LEN], c[LEN]` with `LEN` fixed at 256.
- Function `test()` containing `for (int i = 0; i < LEN; i += 2) a[i] = b[i] + c[i];`
- GCC testsuite directives:
  - `/* { dg-do compile } */`
  - `/* { dg-options "-O3 -mlasx -fno-vect-cost-model" } */`
  - `/* { dg-final { scan-assembler-times "xvstelm.w" 8} } */`

## Control Flow
The source has a single loop stepping by 2 over 256 elements. There are no explicit intrinsics in the C code. The real control-flow interest is in the compiler pipeline:
1. Compile at `-O3` with LASX enabled and vector-cost heuristics relaxed.
2. Let vectorization transform the loop.
3. In the final assembler, require exactly 8 matches of `xvstelm.w`.

## Dependencies
- GCC loop vectorizer and LoongArch backend, rather than `simd_correctness_check.h`.
- The `dg-final` assembler-scan mechanism from the GCC testsuite.
- No `<lasxintrin.h>` dependency; this is backend codegen coverage derived from ordinary C.

## Integration Points
- Complements `lasx-xvst.c`: that file tests store intrinsics semantically at runtime, while this one tests compiler-generated use of `xvstelm.w` from auto-vectorized source.
- Connects front-end loop recognition, vectorizer profitability control, and backend instruction selection in a single minimal test.
- Acts as a target-specific codegen contract for LoongArch LASX assembly output.

## Risks
- The test is tightly coupled to a specific code-generation shape: if GCC produces equally valid but different LASX code, the scan count could fail even with correct semantics.
- Because it is compile-only, it does not validate runtime numerical results.
- The fixed expected count of 8 reflects current vectorization strategy assumptions and may be brittle across backend improvements.

## Test/Build Signals
- Build signal: compile only, with `-O3 -mlasx -fno-vect-cost-model`.
- Assembler signal: final assembly must contain `xvstelm.w` exactly 8 times.
- Structural signal: 14 lines total, making this the purest codegen sentinel in the subset.
