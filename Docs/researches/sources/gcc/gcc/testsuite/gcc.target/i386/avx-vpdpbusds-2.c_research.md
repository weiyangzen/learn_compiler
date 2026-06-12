# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-vpdpbusds-2.c

## Purpose
- This file is a standalone AVX runtime regression for `vpdpbusds` that computes reference results and aborts on any lane mismatch.
- It exercises the intrinsic directly instead of delegating to an included SSE test body, so the file owns both vector setup and correctness checking.

## Important APIs/data structures
- Preprocessor surface: CHECK, TEST.
- Named functions: CALC, TEST.
- Intrinsics/builtins referenced: __builtin_cpu_supports, _mm256_dpbusds_avx_epi32, _mm_dpbusds_avx_epi32.

## Control flow
- Primary execution lives in CALC, TEST, with the testsuite harness entering those functions according to the file’s `dg-do` mode.
- The failure path is explicit: any mismatched computed result reaches `abort()`, which makes the regression immediately visible in the testsuite.

## Dependencies
- Target gating: avxvnni.
- Compilation options: "-O2 -mavxvnni ".
- The AVX cases depend on GCC’s x86 testsuite harness plus the corresponding AVX enable flags (`-mavx`, sometimes `-mfpmath=sse`, `-mno-avx2`, or tuning switches).

## Integration points
- The file plugs directly into DejaGnu’s x86 target suite, where `dg-do`, target requirements, and final scan directives determine whether the case runs, compiles, or only inspects assembly.
- Runtime-gated cases integrate with host feature discovery, which keeps the same source portable across builders that lack AVX10 execution support.

## Risks
- The main risk is regression drift between the intrinsic form being tested and the exact backend pattern the file expects GCC to emit.

## Test/build signals
- File variant: 128-bit or scalar-width, numbered regression variant.
- Testsuite mode: run.
- Effective-target requirements: avxvnni.
- Runtime signal: the test fails by calling `abort()` on mismatched results.
- Runtime signal: unsupported hosts are skipped cleanly instead of failing the suite.
