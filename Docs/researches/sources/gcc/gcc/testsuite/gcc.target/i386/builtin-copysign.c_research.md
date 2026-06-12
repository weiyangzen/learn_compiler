# Research: sources/gcc/gcc/testsuite/gcc.target/i386/builtin-copysign.c

## Purpose
This file is a compile-only GCC i386 testsuite case that exercises compile-only lowering check for __builtin_copysign.

## Important APIs/Data Structures
Key builtins/intrinsics: `__builtin_copysign`, `__builtin_fabs`, and `__float128`. Important vector or mask types: `__float128`.

## Control Flow
Control flow is minimal and mostly exists to present a stable optimization pattern to the backend.

## Dependencies
Key compiler flags come from DejaGnu options such as `"-O2"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated.

## Risks
The primary risk is architectural narrowness: the test is intentionally specific to i386/x86_64 backend behavior and may need updates when instruction selection evolves.

## Test/Build Signals
Mode: `compile`. Build flags: `"-O2"`.
