# Research: sources/gcc/gcc/testsuite/g++.dg/vect/simd-clone-4.h

## Purpose
This file is a openmp simd clone/vectorization regression in the C++ vector testsuite. It exercises GCC's vectorizer and related OpenMP SIMD lowering paths through compile-time acceptance and directive matching.

## Important APIs/data structures
- Declared but externally satisfied interfaces: f0, f1, f2, f3.
- Important data structures or typedef names: S, T.
- OpenMP SIMD contracts under test: declare simd notinbranch, declare simd notinbranch uniform(this), declare simd notinbranch linear(this:sizeof(this)/sizeof(this)), declare simd aligned(this:32) uniform(this) linear(x).

## Control flow
There is no meaningful runtime body here; the test is driven by declarations, includes, pragmas, and DejaGnu expectations. Vector control flow is additionally shaped by OpenMP SIMD pragmas, so the loop or function body is expected to be cloned/lowered with lane semantics in mind.

## Dependencies
The case is largely self-contained and depends mainly on the testsuite harness, target flags, and the front end/middle end behavior implied by the inline directives.

## Integration points
- As a header fixture, the file is integrated by inclusion from a sibling `.cc` or `.c` driver rather than standing alone.

## Risks
Vectorizer heuristics, lane mapping, or SLP pattern changes can invalidate this case even when generated code is still semantically correct, so these tests are sensitive to optimization churn.

## Test/build signals
Build/test signals: 19 source lines, OpenMP pragma lowering.
