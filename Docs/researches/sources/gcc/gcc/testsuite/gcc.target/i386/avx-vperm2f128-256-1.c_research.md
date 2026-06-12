# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-vperm2f128-256-1.c

## Purpose
- This file is a standalone AVX runtime regression for `vperm2f128` that computes reference results and aborts on any lane mismatch.
- It exercises the intrinsic directly instead of delegating to an included SSE test body, so the file owns both vector setup and correctness checking.

## Important APIs/data structures
- Preprocessor surface: CONTROL.
- Named functions: avx_test.
- Intrinsics/builtins referenced: _mm256_set_ps, _mm256_permute2f128_ps, __builtin_memcpy, __builtin_memset.

## Control flow
- Primary execution lives in avx_test, with the testsuite harness entering those functions according to the file’s `dg-do` mode.
- The failure path is explicit: any mismatched computed result reaches `abort()`, which makes the regression immediately visible in the testsuite.

## Dependencies
- Target gating: avx.
- Compilation options: "-O2 -mavx".
- Direct includes: avx-check.h.
- The AVX cases depend on GCC’s x86 testsuite harness plus the corresponding AVX enable flags (`-mavx`, sometimes `-mfpmath=sse`, `-mno-avx2`, or tuning switches).

## Integration points
- The file plugs directly into DejaGnu’s x86 target suite, where `dg-do`, target requirements, and final scan directives determine whether the case runs, compiles, or only inspects assembly.

## Risks
- The main risk is regression drift between the intrinsic form being tested and the exact backend pattern the file expects GCC to emit.

## Test/build signals
- File variant: 256-bit, numbered regression variant.
- Testsuite mode: run.
- Effective-target requirements: avx.
- Runtime signal: the test fails by calling `abort()` on mismatched results.
