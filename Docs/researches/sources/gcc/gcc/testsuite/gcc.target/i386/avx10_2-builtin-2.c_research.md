# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx10_2-builtin-2.c

## Purpose
- This file is an AVX10 `compile` regression centered on `avx10 2-builtin-2`.
- It drives GCC through intrinsic calls, vector operators, or builtins and then constrains the expected assembly so target-specific lowering regressions are caught quickly.

## Important APIs/data structures
- Named functions: foo.
- Intrinsics/builtins referenced: __builtin_ia32_vpdpwsud256.

## Control flow
- Primary execution lives in foo, with the testsuite harness entering those functions according to the file’s `dg-do` mode.

## Dependencies
- Compilation options: "-O0 -march=x86-64-v3 -mavx10.2 -mno-avxvnniint16".
- The AVX10 cases depend on modern `<immintrin.h>` / `<x86intrin.h>` definitions and on the backend recognizing AVX10.1 or AVX10.2 instruction forms.

## Integration points
- The file plugs directly into DejaGnu’s x86 target suite, where `dg-do`, target requirements, and final scan directives determine whether the case runs, compiles, or only inspects assembly.

## Risks
- The main risk is regression drift between the intrinsic form being tested and the exact backend pattern the file expects GCC to emit.

## Test/build signals
- File variant: 128-bit or scalar-width, numbered regression variant.
- Testsuite mode: compile.
