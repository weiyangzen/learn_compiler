# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-div-bitmask.h

## Purpose
This header provides the shared runtime oracle for the `vect-div-bitmask-*` tests. It initializes inputs, calls paired implementations, and asserts that the vectorized and reference forms produce identical arrays.

## Important APIs/data structures
Defined functions: main. Compile-time parameters come from macros such as N, TYPE. Builtin hooks used by the test include __builtin_abort.

## Control flow
Execution centers on main. The file contains 1 `for` loop; representative headers are int i = 0; i < N; ++i. There are 3 explicit conditional branches, which is relevant to if-conversion and masked-operation coverage. Scalar validation loops are fenced with `#pragma GCC novector` so correctness checks do not interfere with the loop being measured.

## Dependencies
Direct includes: <stdio.h>.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for division-by-bitmask simplification. Non-trivial helper call sites include BASE, printf, fun1, fun2, __builtin_abort.

## Risks
Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome. Pattern-recognition coverage depends on middle-end canonicalization; small GIMPLE changes can invalidate dump-based expectations.

## Test/build signals
Primary harness mode is `run`. The file includes scalar-only verification loops to keep correctness checks separate from optimization evidence. As a header, it is not compiled alone; its signal comes from being included by multiple translation units that compare `fun1` and `fun2` outputs.
