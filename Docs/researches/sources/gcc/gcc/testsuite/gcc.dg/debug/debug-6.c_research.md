# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/debug-6.c

## Purpose
This file is a GCC testsuite case for general debug-info generation. It uses struct definitions and references, pointer or function-pointer types to keep the stimulus small while forcing the compiler to exercise the `debug-6.c` scenario.

## Important APIs/Data Structures
- Named types: struct A
- Function definitions: bar2, foo
- Function declarations only: abort, fnptr
- Harness observables: 1 assembler/tree scan directive(s) look for exact emitted artifacts

## Control Flow
The file defines 2 function(s). Control flow is still compact, with 2 `if`, 1 `return`, which keeps the test focused on emitted metadata rather than runtime behavior.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Integration stays narrow: the file is a reduced reproduction fed directly into GCC testsuite compilation and result scanning.

## Risks
- Exact `scan-assembler` or related checks are brittle if GCC renames sections, changes formatting, or emits semantically equivalent debug records differently.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-dA" } */
- Post-compile checks: 1 `scan-assembler`.
