# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/tls-1.c

## Purpose
This file is a GCC testsuite case for general debug-info generation. It uses a minimized declaration or code-generation scenario to keep the stimulus small while forcing the compiler to exercise the `tls-1.c` scenario.

## Important APIs/Data Structures
- Function definitions: foo, main
- Top-level objects or constants: static __thread int vara

## Control Flow
The file defines 2 function(s). Control flow is still compact, with 2 `return`, which keeps the test focused on emitted metadata rather than runtime behavior.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Integration stays narrow: the file is a reduced reproduction fed directly into GCC testsuite compilation and result scanning.

## Risks
- Optimization-sensitive debug tests can fail when unrelated optimizer changes alter variable lifetimes, inlining, or line mapping.

## Test/Build Signals
- /* { dg-do link } */
- /* { dg-options "-O2" } */
- /* { dg-require-effective-target tls } */
