# Research: sources/gcc/gcc/testsuite/g++.dg/vect/simd-clone-2.cc

## Purpose
This file is a openmp simd clone/vectorization regression in the C++ vector testsuite. It exercises GCC's vectorizer and related OpenMP SIMD lowering paths through runtime checks guarded by `abort`.

## Important APIs/data structures
- Function definitions present: do_main, main.
- Declared but externally satisfied interfaces: __attribute__, check_vect, do_main.
- OpenMP SIMD contracts under test: simd reduction(+:r).
- Attributes or standard attributes exercised: aligned (32.
- Included helper surfaces: "../../gcc.dg/vect/tree-vect.h", "simd-clone-3.cc", "simd-clone-2.h".

## Control flow
Executable flow is anchored by do_main, main. Visible control constructs include 5 for, 4 if. Vector control flow is additionally shaped by OpenMP SIMD pragmas, so the loop or function body is expected to be cloned/lowered with lane semantics in mind. Pass/fail at runtime is usually expressed as a small sequence of checks followed by `abort` on mismatch.

## Dependencies
Direct includes: "../../gcc.dg/vect/tree-vect.h", "simd-clone-3.cc", "simd-clone-2.h". Local testsuite coupling comes from "../../gcc.dg/vect/tree-vect.h", "simd-clone-3.cc", "simd-clone-2.h", which usually points at sibling helper headers or target support shims. Compiler builtins referenced directly: __builtin_abort. Runtime/library helpers touched explicitly: __builtin_abort, check_vect.

## Integration points
- Additional harness options: -fopenmp-simd -fno-inline -DONE_FILE, -mavx.
- Effective-target gates: vect_simd_clones.

## Risks
Vectorizer heuristics, lane mapping, or SLP pattern changes can invalidate this case even when generated code is still semantically correct, so these tests are sensitive to optimization churn.

## Test/build signals
Build/test signals: 55 source lines, 2 dg-additional-options markers, 1 dg-require-effective-target markers, runtime abort-based validation, OpenMP pragma lowering.
