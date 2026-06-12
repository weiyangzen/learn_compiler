# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-peel-3-src.c

## Purpose
Covers vectorizer peeling decisions around alignment, source/destination offsets, and epilogue formation. These tests separate the loop body source from the driver in some variants and then use dump checks or runtime validation to confirm the chosen peel strategy. Top intent comments: none. Declared dg-do modes: none.

## Important APIs/data structures
Functions/call targets: NINTS, EXTRA, RES_A, RES_B, RES_C, RES, main1, abort, main, check_vect, and 1 more. File-scope arrays or scalars anchoring the test: EXTRA. Preprocessor knobs and constants: NINTS, EXTRA, N, RES_A, RES_B, RES_C, RES. Attributes shaping optimization behavior: noinline.

## Control flow
The control flow is centered on a compact kernel loop that the vectorizer is expected to analyze, followed by a scalar or `novector` validation pass when the file is runnable. Visible structured control includes 2 `for` loop(s), 2 `if` branch(es). There are 2 explicit return path(s).

## Dependencies
Direct includes: <stdarg.h>, "tree-vect.h". Required effective targets: none. Additional compiler or target options: none. Additional source directives: none. Most tests depend on GCC's DejaGnu harness plus `tree-vect.h` helpers such as `check_vect()` and the configured scan-tree dump machinery rather than on project-local runtime libraries.

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives that select compile/run mode, gate on vector capabilities, and inspect vectorizer dumps. Declared run modes: none. Skip/xfail conditions: none. Key `dg-final` or dump assertions: none. When the file includes another local test fragment, that include is part of the test composition rather than a reusable library boundary.

## Risks
Artificial `asm` barriers are used to stabilize optimization shape; changes in surrounding passes can still alter the exact dump form.

## Test/build signals
Primary harness mode: none. Effective-target gates: none. Extra build flags: none. The file contains 0 `dg-final` postconditions, 0 expected warning directives, and 0 expected error directives. Successful execution is signaled either by clean completion of `main`/`main1` with no `abort` or `__builtin_abort`, or by matching the requested tree-vect dump patterns in compile-only cases.
