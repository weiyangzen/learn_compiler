# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-recurr-pr121256.c

## Purpose
Targets vectorization in the presence of recurrences or loop-carried state, checking when GCC should reject unsafe vectorization or preserve semantics while handling carried values. Top intent comments: none. Declared dg-do modes: none.

## Important APIs/data structures
Functions/call targets: sub_left_prediction_bgr32, main, check_vect, calloc, __builtin_abort. File-scope arrays or scalars anchoring the test: red, green, blue, alpha. Preprocessor knobs and constants: B, G, R, A. Attributes shaping optimization behavior: noipa. Compiler builtins used for failure or semantics checks: __builtin_abort.

## Control flow
The control flow is centered on a compact kernel loop that the vectorizer is expected to analyze, followed by a scalar or `novector` validation pass when the file is runnable. Visible structured control includes 1 `for` loop(s), 1 `if` branch(es).

## Dependencies
Direct includes: <stddef.h>, <stdint.h>, <stdlib.h>, "tree-vect.h". Required effective targets: none. Additional compiler or target options: -mavx2. Additional source directives: none. Most tests depend on GCC's DejaGnu harness plus `tree-vect.h` helpers such as `check_vect()` and the configured scan-tree dump machinery rather than on project-local runtime libraries.

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives that select compile/run mode, gate on vector capabilities, and inspect vectorizer dumps. Declared run modes: none. Skip/xfail conditions: none. Key `dg-final` or dump assertions: none. When the file includes another local test fragment, that include is part of the test composition rather than a reusable library boundary.

## Risks
Recurrence cases are high-risk for wrong-code if loop-carried state is vectorized too aggressively or if scalar initialization/finalization ordering changes.

## Test/build signals
Primary harness mode: none. Effective-target gates: none. Extra build flags: -mavx2. The file contains 0 `dg-final` postconditions, 0 expected warning directives, and 0 expected error directives. Successful execution is signaled either by clean completion of `main`/`main1` with no `abort` or `__builtin_abort`, or by matching the requested tree-vect dump patterns in compile-only cases.
