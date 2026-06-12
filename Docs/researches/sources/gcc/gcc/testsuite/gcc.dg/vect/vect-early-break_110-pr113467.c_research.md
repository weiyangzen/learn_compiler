# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-early-break_110-pr113467.c

## Purpose
This GCC vector testsuite file exercises early-break vectorization in `tree-vect`.

## Important APIs/data structures
Defined functions: gcry_mpi_add_ui, main. Key data structures: structs gcry_mpi and typedefs gcry_mpi_t. Builtin hooks used by the test include __builtin_abort. `tree-vect.h` supplies `check_vect()` and the target-capability scaffolding used across GCC vector tests.

## Control flow
Execution centers on gcry_mpi_add_ui, main. There are 4 explicit conditional branches, which is relevant to if-conversion and masked-operation coverage. It contains 1 `break` statement, so the vectorizer must preserve early-exit semantics. Runnable cases call `check_vect()` before executing the hot loop so unsupported targets are filtered out consistently.

## Dependencies
Direct includes: "tree-vect.h", <stdint.h>. Target prerequisites: vect_early_break, vect_long_long. Compilation depends on test harness options such as vect_early_break.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for early-break vectorization. Non-trivial helper call sites include gcry_mpi_add_ui, check_vect, __builtin_abort. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome. Early-exit semantics are fragile because vector code must preserve the first-terminating iteration. Pattern-recognition coverage depends on middle-end canonicalization; small GIMPLE changes can invalidate dump-based expectations.

## Test/build signals
Primary harness mode is `compile`. Runtime validation is present via `check_vect()` plus explicit array/value checks.
