# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx10_2-partial-bf16-vector-operations-1.c

## Purpose
- This file is an AVX10 `compile target ! ia32` regression centered on `avx10 2-partial-bf16-vector-operations-1`.
- It drives GCC through intrinsic calls, vector operators, or builtins and then constrains the expected assembly so target-specific lowering regressions are caught quickly.

## Important APIs/data structures
- Named functions: foo_mul_4, foo_add_4, foo_div_4, foo_sub_4, foo_mul_2, foo_add_2, foo_div_2, foo_sub_2.
- Assembler mnemonics explicitly checked: vmulbf16, vaddbf16, vdivbf16, vsubbf16.

## Control flow
- Primary execution lives in foo_mul_4, foo_add_4, foo_div_4, foo_sub_4, with the testsuite harness entering those functions according to the file’s `dg-do` mode.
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
- Testsuite mode: compile target ! ia32.
- Assembly checks cover: vmulbf16, vaddbf16, vdivbf16, vsubbf16.
