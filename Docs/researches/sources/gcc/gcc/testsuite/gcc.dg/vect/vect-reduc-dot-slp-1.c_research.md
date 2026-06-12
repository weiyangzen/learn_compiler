# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-reduc-dot-slp-1.c

## Purpose
Exercises vector reduction recognition, covering scalar accumulators, chained reductions, dot products, SAD, FMA, boolean reductions, or reduction ordering depending on the file suffix. The test keeps a scalar reference result or scan-tree expectations so GCC's vector reduction lowering stays correct. Top intent comments: Disabling epilogues until we find a better way to deal with scans.. Declared dg-do modes: compile.

## Important APIs/data structures
Functions/call targets: f. Preprocessor knobs and constants: SIGNEDNESS_1, SIGNEDNESS_2. Attributes shaping optimization behavior: noipa.

## Control flow
The control flow is compile-test-oriented: one or more kernel loops are emitted specifically so tree-vect dump scanning can confirm recognition or rejection. Visible structured control includes 1 `for` loop(s). There are 1 explicit return path(s).

## Dependencies
Direct includes: "tree-vect.h". Required effective targets: vect_int, arm_v8_2a_dotprod_neon_hw { target { aarch64*-*-* || arm*-*-*. Additional compiler or target options: --param vect-epilogues-nomask=0 -fdump-tree-optimized. Additional source directives: none. Most tests depend on GCC's DejaGnu harness plus `tree-vect.h` helpers such as `check_vect()` and the configured scan-tree dump machinery rather than on project-local runtime libraries.

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives that select compile/run mode, gate on vector capabilities, and inspect vectorizer dumps. Declared run modes: compile. Skip/xfail conditions: none. Key `dg-final` or dump assertions: vect_recog_dot_prod_pattern: detected, vect, DOT_PROD_EXPR, optimized. When the file includes another local test fragment, that include is part of the test composition rather than a reusable library boundary.

## Risks
Coverage is target-sensitive because the test only runs or scans on machines that satisfy specific vector feature predicates. Dump-string coupling is brittle: pass renaming, pattern wording changes, or different vectorization strategies can break the test without a user-visible miscompile. Reduction tests can silently shift between scalar reduction, loop vectorization, and SLP forms, so expected dump counts must stay aligned with the intended lowering.

## Test/build signals
Primary harness mode: compile. Effective-target gates: vect_int, arm_v8_2a_dotprod_neon_hw { target { aarch64*-*-* || arm*-*-*. Extra build flags: --param vect-epilogues-nomask=0 -fdump-tree-optimized. The file contains 2 `dg-final` postconditions, 0 expected warning directives, and 0 expected error directives. Successful execution is signaled either by clean completion of `main`/`main1` with no `abort` or `__builtin_abort`, or by matching the requested tree-vect dump patterns in compile-only cases.
