# Research: sources/gcc/gcc/testsuite/gcc.target/i386/bmi-bextr-3.c

## Purpose
This file is a target-specific GCC i386 testsuite case that exercises PR regression test for target/57623. The substantive entry points are `f1`, `f2`, `f3`, and `f4`.

## Important APIs/Data Structures
Functions defined here: `f1`, `f2`, `f3`, and `f4`. Key builtins/intrinsics: `__bextr_u32`, `__bextr_u64`, and `__x86_64__`.

## Control Flow
The file flows through `f1`, `f2`, `f3`, and `f4`.

## Dependencies
Direct includes: `x86intrin.h`. Key compiler flags come from DejaGnu options such as `"-O2 -mbmi"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. Helper headers such as `x86intrin.h` provide target gating, CPUID probes, or common support code used by multiple neighboring tests.

## Risks
The primary risk is architectural narrowness: the test is intentionally specific to i386/x86_64 backend behavior and may need updates when instruction selection evolves.

## Test/Build Signals
Mode: `assemble { target bmi`. Build flags: `"-O2 -mbmi"`.
