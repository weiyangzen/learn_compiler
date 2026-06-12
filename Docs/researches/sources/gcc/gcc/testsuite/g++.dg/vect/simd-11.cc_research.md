# Research: sources/gcc/gcc/testsuite/g++.dg/vect/simd-11.cc

## Purpose
This file is a simd/vectorizer regression in the C++ vector testsuite. It exercises GCC's vectorizer and related OpenMP SIMD lowering paths through compile-time acceptance and directive matching.

## Important APIs/data structures
- Function definitions present: m_fn2.
- Declared but externally satisfied interfaces: ~h, s, t, c, d.
- Important data structures or typedef names: o, p, F, h, t.

## Control flow
Executable flow is anchored by m_fn2. Visible control constructs include 3 for, 1 return.

## Dependencies
The case is largely self-contained and depends mainly on the testsuite harness, target flags, and the front end/middle end behavior implied by the inline directives.

## Integration points
- DejaGnu action: compile.
- Additional harness options: -Ofast.
- Effective-target gates: c++11.

## Risks
Vectorizer heuristics, lane mapping, or SLP pattern changes can invalidate this case even when generated code is still semantically correct, so these tests are sensitive to optimization churn.

## Test/build signals
Build/test signals: 61 source lines, 1 dg-do markers, 1 dg-additional-options markers, 1 dg-require-effective-target markers.
