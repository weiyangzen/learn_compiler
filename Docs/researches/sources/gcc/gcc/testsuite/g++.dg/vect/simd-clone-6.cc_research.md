# Research: sources/gcc/gcc/testsuite/g++.dg/vect/simd-clone-6.cc

## Purpose
This file is a openmp simd clone/vectorization regression in the C++ vector testsuite. It exercises GCC's vectorizer and related OpenMP SIMD lowering paths through runtime checks guarded by `abort`. The case is tied to PR c++/71257.

## Important APIs/data structures
- Function definitions present: foo, do_main, main.
- Declared but externally satisfied interfaces: check_vect.
- Important data structures or typedef names: S.
- OpenMP SIMD contracts under test: declare simd linear(b, c : ref, step (1)), simd.
- GCC pragma surface: GCC novector.
- Preprocessor fixtures: N.
- Included helper surfaces: "../../gcc.dg/vect/tree-vect.h".

## Control flow
Executable flow is anchored by foo, do_main, main. Visible control constructs include 3 for, 1 if, 2 return. Vector control flow is additionally shaped by OpenMP SIMD pragmas, so the loop or function body is expected to be cloned/lowered with lane semantics in mind. Pass/fail at runtime is usually expressed as a small sequence of checks followed by `abort` on mismatch.

## Dependencies
Direct includes: "../../gcc.dg/vect/tree-vect.h". Local testsuite coupling comes from "../../gcc.dg/vect/tree-vect.h", which usually points at sibling helper headers or target support shims. Compiler builtins referenced directly: __builtin_abort. Runtime/library helpers touched explicitly: __builtin_abort, check_vect.

## Integration points
- Additional harness options: -fopenmp-simd -fno-inline, -mavx.
- Effective-target gates: vect_simd_clones.

## Risks
Vectorizer heuristics, lane mapping, or SLP pattern changes can invalidate this case even when generated code is still semantically correct, so these tests are sensitive to optimization churn.

## Test/build signals
Build/test signals: 44 source lines, 2 dg-additional-options markers, 1 dg-require-effective-target markers, runtime abort-based validation, OpenMP pragma lowering.
