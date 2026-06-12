# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-pr12358.c

## Purpose
Acts as a reduced regression test for a specific vectorizer bug report, preserving the minimal loop or intrinsic shape that previously miscompiled, failed analysis, or missed a transform. Top intent comments: none. The file mainly guards the compiler via compile-time dump assertions. Declared dg-do modes: compile.

## Important APIs/data structures
Functions/call targets: __vector_size__, foo. File-scope arrays or scalars anchoring the test: c, p. Attributes shaping optimization behavior: __vector_size__(1.

## Control flow
The control flow is compile-test-oriented: one or more kernel loops are emitted specifically so tree-vect dump scanning can confirm recognition or rejection.

## Dependencies
Direct includes: none. Required effective targets: none. Additional compiler or target options: none. Additional source directives: none. Most tests depend on GCC's DejaGnu harness plus `tree-vect.h` helpers such as `check_vect()` and the configured scan-tree dump machinery rather than on project-local runtime libraries.

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives that select compile/run mode, gate on vector capabilities, and inspect vectorizer dumps. Declared run modes: compile. Skip/xfail conditions: none. Key `dg-final` or dump assertions: none. When the file includes another local test fragment, that include is part of the test composition rather than a reusable library boundary.

## Risks
As a reduced PR reproducer, the file may under-document the original failure mode, so future maintainers need to preserve the exact reduced shape.

## Test/build signals
Primary harness mode: compile. Effective-target gates: none. Extra build flags: none. The file contains 0 `dg-final` postconditions, 0 expected warning directives, and 0 expected error directives. Successful execution is signaled either by clean completion of `main`/`main1` with no `abort` or `__builtin_abort`, or by matching the requested tree-vect dump patterns in compile-only cases.
