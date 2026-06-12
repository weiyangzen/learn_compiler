# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-shift-7.c

## Purpose
Exercises vectorizer handling of shifts and related bit manipulation, often with mixed-width values or large-array coverage to force real loop vectorization instead of scalar simplification. Top intent comments: none. Declared dg-do modes: none.

## Important APIs/data structures
Functions/call targets: FN, name, optimize, main, check_vect, foo_vec, foo_novec, abort. File-scope arrays or scalars anchoring the test: N. Preprocessor knobs and constants: N, M, FN. Attributes shaping optimization behavior: noipa. Pragmas steering vectorization or OpenMP SIMD behavior: #pragma GCC push_options, #pragma GCC optimize ("O0"), #pragma GCC pop_options, #pragma GCC novector.

## Control flow
The control flow is centered on a compact kernel loop that the vectorizer is expected to analyze, followed by a scalar or `novector` validation pass when the file is runnable. A `#pragma GCC novector` region explicitly preserves the scalar reference path. Visible structured control includes 4 `for` loop(s), 1 `if` branch(es). There are 1 explicit return path(s).

## Dependencies
Direct includes: <stdarg.h>, <stdint.h>, "tree-vect.h". Required effective targets: vect_shift, vect_int. Additional compiler or target options: --param max-completely-peel-times=6. Additional source directives: none. Most tests depend on GCC's DejaGnu harness plus `tree-vect.h` helpers such as `check_vect()` and the configured scan-tree dump machinery rather than on project-local runtime libraries.

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives that select compile/run mode, gate on vector capabilities, and inspect vectorizer dumps. Declared run modes: none. Skip/xfail conditions: none. Key `dg-final` or dump assertions: none. When the file includes another local test fragment, that include is part of the test composition rather than a reusable library boundary.

## Risks
Coverage is target-sensitive because the test only runs or scans on machines that satisfy specific vector feature predicates.

## Test/build signals
Primary harness mode: none. Effective-target gates: vect_shift, vect_int. Extra build flags: --param max-completely-peel-times=6. The file contains 0 `dg-final` postconditions, 0 expected warning directives, and 0 expected error directives. Successful execution is signaled either by clean completion of `main`/`main1` with no `abort` or `__builtin_abort`, or by matching the requested tree-vect dump patterns in compile-only cases.
