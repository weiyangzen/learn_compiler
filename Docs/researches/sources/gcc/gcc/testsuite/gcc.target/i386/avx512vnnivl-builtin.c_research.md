# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vnnivl-builtin.c

## Purpose
This file is a compile-only GCC i386 testsuite case that exercises compile-only lowering check for __attribute__. The substantive entry points are `foo`.

## Important APIs/Data Structures
Functions defined here: `foo`. Key builtins/intrinsics: `__attribute__` and `__builtin_ia32_vpdpbusd_v8si`.

## Control Flow
The file flows through `foo`.

## Dependencies
Key compiler flags come from DejaGnu options such as `"-O0 -mno-avxvnni -mavx512vnni -mavx512vl"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated.

## Risks
The primary risk is architectural narrowness: the test is intentionally specific to i386/x86_64 backend behavior and may need updates when instruction selection evolves.

## Test/Build Signals
Mode: `compile`. Build flags: `"-O0 -mno-avxvnni -mavx512vnni -mavx512vl"`.
