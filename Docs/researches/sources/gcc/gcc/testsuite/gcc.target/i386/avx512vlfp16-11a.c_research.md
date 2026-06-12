# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vlfp16-11a.c

## Purpose
This file is a compile-only GCC i386 testsuite case that exercises compile-only lowering check for __attribute__. The substantive entry points are `vadd128`, `vadd256`, `vsub128`, `vsub256`, and `vmul128`.

## Important APIs/Data Structures
Functions defined here: `vadd128`, `vadd256`, `vsub128`, `vsub256`, `vmul128`, `vmul256`, `vdiv128`, and `vdiv256`. Key builtins/intrinsics: `__attribute__`, `__m128h`, and `__m256h`. Important vector or mask types: `__m128h` and `__m256h`.

## Control Flow
The file flows through `vadd128`, `vadd256`, `vsub128`, `vsub256`, and `vmul128`.

## Dependencies
Direct includes: `immintrin.h`. Key compiler flags come from DejaGnu options such as `"-O2 -mavx512fp16 -mavx512vl"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. Helper headers such as `immintrin.h` provide target gating, CPUID probes, or common support code used by multiple neighboring tests.

## Risks
The primary risk is architectural narrowness: the test is intentionally specific to i386/x86_64 backend behavior and may need updates when instruction selection evolves.

## Test/Build Signals
Mode: `compile`. Build flags: `"-O2 -mavx512fp16 -mavx512vl"`.
