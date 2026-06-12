# Research: sources/gcc/gcc/testsuite/g++.dg/vect/vect-early-break_2.cc

## Purpose
This file is a loop-vectorizer regression in the C++ vector testsuite. It exercises GCC's vectorizer and related OpenMP SIMD lowering paths through runtime checks guarded by `abort`.

## Important APIs/data structures
- Function definitions present: exact_div, vect_grouped_store_supported.
- Declared but externally satisfied interfaces: fancy_abort, int_vector_builder, sel.
- Important data structures or typedef names: poly_int_pod, vec_prefix, va_heap.
- Attributes or standard attributes exercised: __noreturn__.

## Control flow
Executable flow is anchored by exact_div, vect_grouped_store_supported. Visible control constructs include 2 for, 4 return. Pass/fail at runtime is usually expressed as a small sequence of checks followed by `abort` on mismatch.

## Dependencies
The case is largely self-contained and depends mainly on the testsuite harness, target flags, and the front end/middle end behavior implied by the inline directives.

## Integration points
- DejaGnu action: compile.
- Additional harness options: -w -O2.
- Effective-target gates: vect_early_break, vect_int.

## Risks
Vectorizer heuristics, lane mapping, or SLP pattern changes can invalidate this case even when generated code is still semantically correct, so these tests are sensitive to optimization churn.

## Test/build signals
Build/test signals: 61 source lines, 1 dg-do markers, 1 dg-additional-options markers, 2 dg-require-effective-target markers, runtime abort-based validation.
