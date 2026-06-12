# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/bid-non-canonical-d128-1.c

## Purpose
This file is a GCC testsuite case for decimal floating-point parsing and code generation. It uses union layout or access, decimal floating-point types to keep the stimulus small while forcing the compiler to exercise the `bid-non-canonical-d128-1.c` scenario.

## Important APIs/Data Structures
- Named types: union u
- Function definitions: main
- Function declarations only: abort, exit
- Attributes/keywords under test: _Decimal128

## Control Flow
The file defines 1 function(s). Control flow is still compact, with 1 `if`, which keeps the test focused on emitted metadata rather than runtime behavior.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Other listed files consume this header/source as support input: sources/gcc/gcc/testsuite/gcc.dg/dfp/bid-non-canonical-d128-3.c

## Risks
- The reduced cross-file setup means subtle include-order or forward-declaration changes can invalidate the intended scenario quickly.
- Optimization-sensitive debug tests can fail when unrelated optimizer changes alter variable lifetimes, inlining, or line mapping.

## Test/Build Signals
- /* { dg-do run { target { lp64 && dfprt } } } */
- /* { dg-options "-std=gnu23 -O2" } */
- /* { dg-do run { target { lp64 && dfprt } } } */
- /* { dg-require-effective-target dfp_bid } */
