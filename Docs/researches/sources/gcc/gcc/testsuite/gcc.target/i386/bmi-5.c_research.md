# Research: sources/gcc/gcc/testsuite/gcc.target/i386/bmi-5.c

## Purpose
This file is a target-specific GCC i386 testsuite case that exercises target-specific compiler test. The substantive entry points are `main`.

## Important APIs/Data Structures
Functions defined here: `main`. Key builtins/intrinsics: `__tzcnt_u64`.

## Control Flow
The file flows through `main`. `main` drives the assertions directly and aborts or exits based on the observed behavior.

## Dependencies
Direct includes: `x86intrin.h`. Key compiler flags come from DejaGnu options such as `"-O2 -mbmi"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. Helper headers such as `x86intrin.h` provide target gating, CPUID probes, or common support code used by multiple neighboring tests.

## Risks
The primary risk is architectural narrowness: the test is intentionally specific to i386/x86_64 backend behavior and may need updates when instruction selection evolves.

## Test/Build Signals
Mode: `link { target { ! ia32`. Build flags: `"-O2 -mbmi"`.
