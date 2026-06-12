# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/bid-non-canonical-d128-3.c

## Purpose
This file is a GCC testsuite case for decimal floating-point parsing and code generation. It uses decimal floating-point types to keep the stimulus small while forcing the compiler to exercise the `bid-non-canonical-d128-3.c` scenario.

## Important APIs/Data Structures
- Attributes/keywords under test: _Decimal128

## Control Flow
There is no meaningful runtime path. The file relies on declarations, definitions, or initializers at file scope so the compiler must encode the targeted language construct in diagnostics or debug info.

## Dependencies
- Local includes within the listed subset: sources/gcc/gcc/testsuite/gcc.dg/dfp/bid-non-canonical-d128-1.c
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Cross-file integration is limited to the listed sibling headers; include order and visibility are part of the tested contract.

## Risks
- The reduced cross-file setup means subtle include-order or forward-declaration changes can invalidate the intended scenario quickly.
- Optimization-sensitive debug tests can fail when unrelated optimizer changes alter variable lifetimes, inlining, or line mapping.

## Test/Build Signals
- /* { dg-do run { target { lp64 && dfprt } } } */
- /* { dg-options "-std=gnu23 -O0" } */
- /* { dg-do run { target { lp64 && dfprt } } } */
- /* { dg-require-effective-target dfp_bid } */
