# Research: sources/gcc/gcc/testsuite/gcc.target/i386/bmi-tzcnt-1.c

## Purpose
This file is a run-time GCC i386 testsuite case that exercises runtime validation for __tzcnt_u64. The substantive entry points are `calc_tzcnt_u64`, `while`, and `bmi_test`.

## Important APIs/Data Structures
Functions defined here: `calc_tzcnt_u64`, `while`, and `bmi_test`. Key builtins/intrinsics: `__tzcnt_u64`.

## Control Flow
The file flows through `calc_tzcnt_u64`, `while`, and `bmi_test`. The actual validation lives in `bmi_test`, which is typically reached through a helper harness or target gate. Most failure paths terminate via `abort`/`__builtin_abort`, so any mismatch becomes an immediate test failure.

## Dependencies
Direct includes: `x86intrin.h` and `bmi-check.h`. Key compiler flags come from DejaGnu options such as `"-O2 -mbmi -fno-inline"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. Helper headers such as `x86intrin.h` and `bmi-check.h` provide target gating, CPUID probes, or common support code used by multiple neighboring tests.

## Risks
The chosen optimization flags are part of the contract, so backend or middle-end changes under different optimization assumptions may alter the expected result.

## Test/Build Signals
Mode: `run { target { bmi && { ! ia32`. Build flags: `"-O2 -mbmi -fno-inline"`.
