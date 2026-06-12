# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-bool-cmp.c

## Purpose
This GCC vector testsuite file exercises boolean compare lowering in `tree-vect`. The source comment frames it as: PR tree-optimization/71488.

## Important APIs/data structures
Defined functions: eq, ne, lt, le, gt, ge, check, main. Key data structures: typedefs i. Builtin hooks used by the test include __builtin_abort. Attributes affecting code generation include noclone,noinline. `tree-vect.h` supplies `check_vect()` and the target-capability scaffolding used across GCC vector tests.

## Control flow
Execution centers on eq, ne, lt, le, gt, ge, check, main. The file contains 2 `for` loops; representative headers are i = 0; i < size; i++, i = 0; i < 32; i++. There are 1 explicit conditional branch, which is relevant to if-conversion and masked-operation coverage. Scalar validation loops are fenced with `#pragma GCC novector` so correctness checks do not interfere with the loop being measured. Runnable cases call `check_vect()` before executing the hot loop so unsupported targets are filtered out consistently.

## Dependencies
Direct includes: "tree-vect.h". Target prerequisites: vect_int, vect_pack_trunc.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for boolean compare lowering. Non-trivial helper call sites include fn1, fn2, fn3, fn4, fn5, fn6, fn7, fn8, and 22 more. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Pattern-recognition coverage depends on middle-end canonicalization; small GIMPLE changes can invalidate dump-based expectations.

## Test/build signals
Primary harness mode is `run`. Runtime validation is present via `check_vect()` plus explicit array/value checks. The file includes scalar-only verification loops to keep correctness checks separate from optimization evidence.
