# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-align-3.c

## Purpose
This GCC vector testsuite file exercises alignment analysis in `tree-vect`.

## Important APIs/data structures
Defined functions: f1, f2, f3, f4. Builtin hooks used by the test include __builtin_unreachable.

## Control flow
Execution centers on f1, f2, f3, f4. The file contains 2 `for` loops; representative headers are i = x + 256; i < y; i++, i = x + 256; i < x + y; i++. There are 6 explicit conditional branches, which is relevant to if-conversion and masked-operation coverage.

## Dependencies
Target prerequisites: vect_int. Compilation depends on test harness options such as bind_pic_locally. DejaGnu action mode: compile.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for alignment analysis. Non-trivial helper call sites include f1, f2, __builtin_unreachable, f3, f4. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Pattern-recognition coverage depends on middle-end canonicalization; small GIMPLE changes can invalidate dump-based expectations.

## Test/build signals
Primary harness mode is `compile`.
