# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-early-break_124-pr114403.c

## Purpose
This GCC vector testsuite file exercises early-break vectorization in `tree-vect`. The source comment frames it as: Copy an ascii buffer. We need to trigger the loop to exit from the condition where we have more data to copy but not enough space. For this test that means that OVL must be > SZ..

## Important APIs/data structures
Defined functions: main. Key data structures: structs _buff_t and typedefs PV, foo. Builtin hooks used by the test include __builtin_memcpy, __builtin_abort, __builtin_memcmp. Attributes affecting code generation include noipa. `tree-vect.h` supplies `check_vect()` and the target-capability scaffolding used across GCC vector tests.

## Control flow
Execution centers on main. The file contains 2 `for` loops; representative headers are int i = 0; i < OVL; i++, int i = 0; i < NUM - 1; i++. There are 4 explicit conditional branches, which is relevant to if-conversion and masked-operation coverage. Scalar validation loops are fenced with `#pragma GCC novector` so correctness checks do not interfere with the loop being measured. Runnable cases call `check_vect()` before executing the hot loop so unsupported targets are filtered out consistently.

## Dependencies
Direct includes: "tree-vect.h". Target prerequisites: vect_early_break_hw, vect_long_long. Compilation depends on test harness options such as vect_early_break.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for early-break vectorization. Non-trivial helper call sites include copy, __builtin_memcpy, check_vect, __builtin_abort, __builtin_memcmp. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome. Pattern-recognition coverage depends on middle-end canonicalization; small GIMPLE changes can invalidate dump-based expectations.

## Test/build signals
Primary harness mode is `run`. Runtime validation is present via `check_vect()` plus explicit array/value checks. The file includes scalar-only verification loops to keep correctness checks separate from optimization evidence.
