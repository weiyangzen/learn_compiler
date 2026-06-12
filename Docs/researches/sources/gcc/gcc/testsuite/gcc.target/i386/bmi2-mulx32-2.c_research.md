# Research: sources/gcc/gcc/testsuite/gcc.target/i386/bmi2-mulx32-2.c

## Purpose
This file is a run-time GCC i386 testsuite case that exercises runtime validation for __attribute__. The substantive entry points are `calc_mul_u32`, `calc_mulx_u32`, and `bmi2_test`.

## Important APIs/Data Structures
Functions defined here: `calc_mul_u32`, `calc_mulx_u32`, and `bmi2_test`. Key builtins/intrinsics: `__attribute__`.

## Control Flow
The file flows through `calc_mul_u32`, `calc_mulx_u32`, and `bmi2_test`. The actual validation lives in `bmi2_test`, which is typically reached through a helper harness or target gate. Most failure paths terminate via `abort`/`__builtin_abort`, so any mismatch becomes an immediate test failure.

## Dependencies
Direct includes: `x86intrin.h` and `bmi2-check.h`. Key compiler flags come from DejaGnu options such as `"-mbmi2 -O2"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. Helper headers such as `x86intrin.h` and `bmi2-check.h` provide target gating, CPUID probes, or common support code used by multiple neighboring tests.

## Risks
The primary risk is architectural narrowness: the test is intentionally specific to i386/x86_64 backend behavior and may need updates when instruction selection evolves.

## Test/Build Signals
Mode: `run { target { bmi2 && ia32`. Build flags: `"-mbmi2 -O2"`.
