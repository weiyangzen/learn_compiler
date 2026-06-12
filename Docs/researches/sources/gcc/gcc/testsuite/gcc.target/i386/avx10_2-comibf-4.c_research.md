# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx10_2-comibf-4.c

## Purpose
- This file is an AVX10 `run target avx10_2` regression centered on `avx10 2-comibf-4`.
- It drives GCC through intrinsic calls, vector operators, or builtins and then constrains the expected assembly so target-specific lowering regressions are caught quickly.

## Important APIs/data structures
- Named functions: foo1, foo2, foo3, main.
- Intrinsics/builtins referenced: __builtin_cpu_supports, __builtin_abort.

## Control flow
- Primary execution lives in foo1, foo2, foo3, main, with the testsuite harness entering those functions according to the file’s `dg-do` mode.
- The failure path is explicit: any mismatched computed result reaches `abort()`, which makes the regression immediately visible in the testsuite.

## Dependencies
- Compilation options: "-march=x86-64-v3 -O2".
- Direct includes: avx10_2-comibf-3.c.
- The AVX10 cases depend on modern `<immintrin.h>` / `<x86intrin.h>` definitions and on the backend recognizing AVX10.1 or AVX10.2 instruction forms.

## Integration points
- The file plugs directly into DejaGnu’s x86 target suite, where `dg-do`, target requirements, and final scan directives determine whether the case runs, compiles, or only inspects assembly.
- Runtime-gated cases integrate with host feature discovery, which keeps the same source portable across builders that lack AVX10 execution support.

## Risks
- The main risk is regression drift between the intrinsic form being tested and the exact backend pattern the file expects GCC to emit.

## Test/build signals
- File variant: 128-bit or scalar-width, numbered regression variant.
- Testsuite mode: run target avx10_2.
- Runtime signal: the test fails by calling `abort()` on mismatched results.
- Runtime signal: unsupported hosts are skipped cleanly instead of failing the suite.
