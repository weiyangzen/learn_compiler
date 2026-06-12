# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-vzeroall-2.c

## Purpose
- This file is a runtime AVX regression for `avx-vzeroall-2.c` that validates the architectural effect of `_mm256_zeroall` on live YMM register state.
- The test snapshots each architectural register with inline assembly after the intrinsic executes and compares the saved image against an all-zero expectation.

## Important APIs/data structures
- Named functions: avx_test.
- Intrinsics/builtins referenced: _mm_loadu_si128, _mm256_zeroall, _mm_storeu_si128, __builtin_memcmp.

## Control flow
- The test loads a known vector into a YMM register, executes `_mm256_zeroall`, spills every architectural YMM register to memory with inline `vmovdqu`, and aborts if any byte remains nonzero.
- A final store of the pre-zeroed source value keeps the loaded vector live long enough for the optimizer to respect the setup sequence.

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
- File variant: 128-bit or scalar-width, numbered regression variant.
- Testsuite mode: run.
- Effective-target requirements: avx.
- Runtime signal: the test fails by calling `abort()` on mismatched results.
