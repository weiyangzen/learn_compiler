# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-early-break_117-pr113734.c

## Purpose
This GCC vector testsuite file exercises early-break vectorization in `tree-vect`.

## Important APIs/data structures
Defined functions: main. Compile-time parameters come from macros such as N. Builtin hooks used by the test include __builtin_abort. Attributes affecting code generation include noipa. `tree-vect.h` supplies `check_vect()` and the target-capability scaffolding used across GCC vector tests.

## Control flow
Execution centers on main. The file contains 1 `for` loop; representative headers are int j = 0; j < N; j++. There are 1 explicit conditional branch, which is relevant to if-conversion and masked-operation coverage. Runnable cases call `check_vect()` before executing the hot loop so unsupported targets are filtered out consistently.

## Dependencies
Direct includes: "tree-vect.h". Target prerequisites: vect_early_break_hw, vect_int. Compilation depends on test harness options such as vect_early_break, -O3.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for early-break vectorization. Non-trivial helper call sites include check_vect, __builtin_abort. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Pattern-recognition coverage depends on middle-end canonicalization; small GIMPLE changes can invalidate dump-based expectations.

## Test/build signals
Primary harness mode is `run`. Runtime validation is present via `check_vect()` plus explicit array/value checks.
