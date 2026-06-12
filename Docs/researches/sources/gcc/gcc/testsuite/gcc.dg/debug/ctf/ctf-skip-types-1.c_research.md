# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/ctf/ctf-skip-types-1.c

## Purpose
This file is a GCC testsuite case for CTF debug-info emission. It uses enum declarations, typedef resolution, array typing or indexing to keep the stimulus small while forcing the compiler to exercise the `ctf-skip-types-1.c` scenario.

## Important APIs/Data Structures
- Named types: enum gomp_schedule_type
- Function declarations only: __attribute__
- Top-level objects or constants: La_x86_64_xmm a1; complex char a; complex signed char b; complex unsigned char c
- Attributes/keywords under test: __attribute__
- Harness observables: 2 assembler/tree scan directive(s) look for exact emitted artifacts

## Control Flow
There is no meaningful runtime path. The file relies on declarations, definitions, or initializers at file scope so the compiler must encode the targeted language construct in diagnostics or debug info.

## Dependencies
- Non-local includes named in the file: complex.h
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Targets the CTF back end by compiling with `-gctf`, often plus `-dA` so assembler sections can be scanned.

## Risks
- Exact `scan-assembler` or related checks are brittle if GCC renames sections, changes formatting, or emits semantically equivalent debug records differently.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-gctf -dA" } */
- /* { dg-require-effective-target libc_has_complex_functions } */
- Post-compile checks: 2 `scan-assembler-times`, 2 `scan-assembler`.
