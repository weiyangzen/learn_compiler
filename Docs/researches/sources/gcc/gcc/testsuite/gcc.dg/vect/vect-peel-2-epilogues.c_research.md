# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-peel-2-epilogues.c

## Purpose
Covers vectorizer peeling decisions around alignment, source/destination offsets, and epilogue formation. These tests separate the loop body source from the driver in some variants and then use dump checks or runtime validation to confirm the chosen peel strategy. Top intent comments: none. Declared dg-do modes: none.

## Important APIs/data structures
The file is mostly directive-driven; the important API surface is the tested loop plus the dg directives that constrain compilation and dump matching.

## Control flow
The control flow is compile-test-oriented: one or more kernel loops are emitted specifically so tree-vect dump scanning can confirm recognition or rejection.

## Dependencies
Direct includes: "vect-peel-2-src.c". Required effective targets: vect_int. Additional compiler or target options: none. Additional source directives: none. Cross-file dependencies within this work item: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-peel-2-src.c. Most tests depend on GCC's DejaGnu harness plus `tree-vect.h` helpers such as `check_vect()` and the configured scan-tree dump machinery rather than on project-local runtime libraries.

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives that select compile/run mode, gate on vector capabilities, and inspect vectorizer dumps. Declared run modes: none. Skip/xfail conditions: none. Key `dg-final` or dump assertions: none. When the file includes another local test fragment, that include is part of the test composition rather than a reusable library boundary.

## Risks
Coverage is target-sensitive because the test only runs or scans on machines that satisfy specific vector feature predicates.

## Test/build signals
Primary harness mode: none. Effective-target gates: vect_int. Extra build flags: none. The file contains 0 `dg-final` postconditions, 0 expected warning directives, and 0 expected error directives. Successful execution is signaled either by clean completion of `main`/`main1` with no `abort` or `__builtin_abort`, or by matching the requested tree-vect dump patterns in compile-only cases.
