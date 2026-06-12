# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-concat-128-256.c

## Purpose
This compile-only test checks the exact code sequence GCC emits for LASX builtins that concatenate two 128-bit vectors into one 256-bit vector or cast a 128-bit vector to a 256-bit type.

## Important APIs/Data Structures
- Builtins under test: `__builtin_lasx_concat_128_s`, `__builtin_lasx_concat_128_d`, `__builtin_lasx_concat_128`, `__builtin_lasx_cast_128_s`, `__builtin_lasx_cast_128_d`, `__builtin_lasx_cast_128`.
- Functions `foo1` through `foo6` each isolate one builtin.
- `check-function-bodies` directives embed expected assembly bodies in comments.

## Control Flow
- Each function is a one-line wrapper returning a builtin result.
- DejaGnu extracts the expected regex body from comments and compares it to actual assembly.

## Dependencies
- `<lasxintrin.h>`.
- Target restriction `loongarch64*-*-*`.
- `-mabi=lp64d -O2 -mlasx`.

## Integration Points
- Serves as the codegen counterpart to the runtime semantic test `vect-concat-128-256-result.c`.
- Exercises ABI-sensitive movement between GPRs, LSX registers, and LASX registers.

## Risks
- Very tightly coupled to current register transfer strategy and instruction selection.
- Equivalent codegen with a different but valid sequence would fail the test.

## Test/Build Signals
- `dg-final { check-function-bodies "**" "" }`.
- Expected instructions include `vinsgr2vr.d`, `xvpermi.q`, and `xvst`.
- Compile-only.
