# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-reduc-chain-2.c

## Purpose
Exercises vector reduction recognition, covering scalar accumulators, chained reductions, dot products, SAD, FMA, boolean reductions, or reduction ordering depending on the file suffix. The test keeps a scalar reference result or scan-tree expectations so GCC's vector reduction lowering stays correct. Top intent comments: Disabling epilogues until we find a better way to deal with scans.. Declared dg-do modes: none.

## Important APIs/data structures
Functions/call targets: fn, BASE2, BASE3, BASE4, main, check_vect, __builtin_abort. Preprocessor knobs and constants: N, SIGNEDNESS_1, SIGNEDNESS_2, SIGNEDNESS_3, SIGNEDNESS_4, BASE2, BASE3, BASE4, OFFSET. Attributes shaping optimization behavior: noipa. Pragmas steering vectorization or OpenMP SIMD behavior: #pragma GCC novector. Compiler builtins used for failure or semantics checks: __builtin_abort.

## Control flow
The control flow is centered on a compact kernel loop that the vectorizer is expected to analyze, followed by a scalar or `novector` validation pass when the file is runnable. A `#pragma GCC novector` region explicitly preserves the scalar reference path. Visible structured control includes 2 `for` loop(s), 1 `if` branch(es). There are 1 explicit return path(s).

## Dependencies
Direct includes: "tree-vect.h". Required effective targets: vect_int, arm_v8_2a_dotprod_neon_hw { target { aarch64*-*-* || arm*-*-*. Additional compiler or target options: --param vect-epilogues-nomask=0. Additional source directives: none. Most tests depend on GCC's DejaGnu harness plus `tree-vect.h` helpers such as `check_vect()` and the configured scan-tree dump machinery rather than on project-local runtime libraries.

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives that select compile/run mode, gate on vector capabilities, and inspect vectorizer dumps. Declared run modes: none. Skip/xfail conditions: none. Key `dg-final` or dump assertions: vect_recog_dot_prod_pattern: detected, vect, vectorizing SLP node starting from: \\S+ = DOT_PROD_EXPR. When the file includes another local test fragment, that include is part of the test composition rather than a reusable library boundary.

## Risks
Coverage is target-sensitive because the test only runs or scans on machines that satisfy specific vector feature predicates. Dump-string coupling is brittle: pass renaming, pattern wording changes, or different vectorization strategies can break the test without a user-visible miscompile. Reduction tests can silently shift between scalar reduction, loop vectorization, and SLP forms, so expected dump counts must stay aligned with the intended lowering.

## Test/build signals
Primary harness mode: none. Effective-target gates: vect_int, arm_v8_2a_dotprod_neon_hw { target { aarch64*-*-* || arm*-*-*. Extra build flags: --param vect-epilogues-nomask=0. The file contains 4 `dg-final` postconditions, 0 expected warning directives, and 0 expected error directives. Successful execution is signaled either by clean completion of `main`/`main1` with no `abort` or `__builtin_abort`, or by matching the requested tree-vect dump patterns in compile-only cases.
