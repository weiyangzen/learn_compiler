# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx10_2-partial-bf16-vector-fma-1.c

## Purpose
- This file is an AVX10 `compile` regression centered on `avx10 2-partial-bf16-vector-fma-1`.
- It drives GCC through intrinsic calls, vector operators, or builtins and then constrains the expected assembly so target-specific lowering regressions are caught quickly.

## Important APIs/data structures
- Named functions: foo_madd_64, foo_msub_64, foo_nmadd_64, foo_nmsub_64, foo_madd_32, foo_msub_32, foo_nmadd_32, foo_nmsub_32.
- Assembler mnemonics explicitly checked: vfmadd132bf16, vfmsub132bf16, vfnmadd132bf16, vfnmsub132bf16.

## Control flow
- Primary execution lives in foo_madd_64, foo_msub_64, foo_nmadd_64, foo_nmsub_64, with the testsuite harness entering those functions according to the file’s `dg-do` mode.
- After compilation, `dg-final` directives inspect the emitted assembly to ensure the expected mnemonic or count survives optimization.

## Dependencies
- Compilation options: "-march=x86-64-v3 -mavx10.2 -O2".
- The AVX10 cases depend on modern `<immintrin.h>` / `<x86intrin.h>` definitions and on the backend recognizing AVX10.1 or AVX10.2 instruction forms.

## Integration points
- The file plugs directly into DejaGnu’s x86 target suite, where `dg-do`, target requirements, and final scan directives determine whether the case runs, compiles, or only inspects assembly.

## Risks
- Assembler-string checks are brittle: harmless scheduling, syntax, or register-allocation changes can fail the test even when semantics remain correct.

## Test/build signals
- File variant: 128-bit or scalar-width, numbered regression variant.
- Testsuite mode: compile.
- Assembly checks cover: vfmadd132bf16, vfmsub132bf16, vfnmadd132bf16, vfnmsub132bf16.
