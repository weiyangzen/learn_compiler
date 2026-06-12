# Research: sources/gcc/gcc/testsuite/g++.dg/vect/vect-early-break_4-pr113137.cc

## Purpose
This file is a loop-vectorizer regression in the C++ vector testsuite. It exercises GCC's vectorizer and related OpenMP SIMD lowering paths through compile-time acceptance and directive matching.

## Important APIs/data structures
- Function definitions present: c.
- Declared but externally satisfied interfaces: a.
- Attributes or standard attributes exercised: __noreturn__.

## Control flow
Executable flow is anchored by c. Visible control constructs include 1 while.

## Dependencies
The case is largely self-contained and depends mainly on the testsuite harness, target flags, and the front end/middle end behavior implied by the inline directives.

## Integration points
- DejaGnu action: compile.
- Effective-target gates: vect_early_break, vect_int.

## Risks
Vectorizer heuristics, lane mapping, or SLP pattern changes can invalidate this case even when generated code is still semantically correct, so these tests are sensitive to optimization churn.

## Test/build signals
Build/test signals: 15 source lines, 1 dg-do markers, 2 dg-require-effective-target markers.
