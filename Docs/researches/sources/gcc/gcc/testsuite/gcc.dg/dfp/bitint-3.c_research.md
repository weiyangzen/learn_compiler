# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/bitint-3.c

## Purpose
This file is a GCC testsuite case for decimal floating-point parsing and code generation. It uses decimal floating-point types, bit-precise integer interactions to keep the stimulus small while forcing the compiler to exercise the `bitint-3.c` scenario.

## Important APIs/Data Structures
- Function definitions: __attribute__, main
- Attributes/keywords under test: __attribute__, _Decimal128, _BitInt

## Control Flow
The file defines 2 function(s). Control flow is still compact, with 12 `if`, 4 `return`, which keeps the test focused on emitted metadata rather than runtime behavior.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Integration stays narrow: the file is a reduced reproduction fed directly into GCC testsuite compilation and result scanning.

## Risks
- Optimization-sensitive debug tests can fail when unrelated optimizer changes alter variable lifetimes, inlining, or line mapping.

## Test/Build Signals
- /* { dg-options "-O2 -std=c23 -pedantic-errors" } */
- /* { dg-require-effective-target bitint } */
