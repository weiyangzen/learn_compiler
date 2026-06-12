# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-vround-2.c

## Purpose
- This file is a standalone AVX runtime regression for `vround` that computes reference results and aborts on any lane mismatch.
- It exercises the intrinsic directly instead of delegating to an included SSE test body, so the file owns both vector setup and correctness checking.

## Important APIs/data structures
- Preprocessor surface: CHECK_H, TEST, SRC.
- Named functions: TEST.
- Intrinsics/builtins referenced: _mm_set1_pd, _mm_set_pd, _mm_set1_ps, _mm_set_ps, _mm256_set_pd, _mm256_set_ps.

## Control flow
- Primary execution lives in TEST, with the testsuite harness entering those functions according to the file’s `dg-do` mode.
- The failure path is explicit: any mismatched computed result reaches `abort()`, which makes the regression immediately visible in the testsuite.

## Dependencies
- Target gating: avx.
- Compilation options: "-Ofast -mavx -mno-avx2".
- The AVX cases depend on GCC’s x86 testsuite harness plus the corresponding AVX enable flags (`-mavx`, sometimes `-mfpmath=sse`, `-mno-avx2`, or tuning switches).

## Integration points
- The file plugs directly into DejaGnu’s x86 target suite, where `dg-do`, target requirements, and final scan directives determine whether the case runs, compiles, or only inspects assembly.

## Risks
- The main risk is regression drift between the intrinsic form being tested and the exact backend pattern the file expects GCC to emit.

## Test/build signals
- File variant: 128-bit or scalar-width, numbered regression variant.
- Testsuite mode: run.
- Effective-target requirements: avx.
- Runtime signal: the test fails by calling `abort()` on mismatched results.
