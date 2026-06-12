# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/stale-frame-1.c

## Purpose
This file is a GCC static analyzer regression test. It concentrates on `dereferencing pointer 'global_ptr' to within stale stack frame`.

## Important APIs and data structures
Defined entry points/helpers include `__attribute__`, `test_1`, `test_2`, `test_3`. The exercised APIs are ordinary calls such as `called_by_test_1`, `test_1`, `called_by_test_2`, `test_2`, `called_by_test_3`, `test_3`. State is mostly carried through scalars, pointers, and temporary expressions rather than custom aggregates.

## Control flow
Control is partitioned across helper routines `__attribute__`, `test_1`, `test_2`, `test_3`. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `dereferencing pointer 'global_ptr' to within stale stack frame` according to the embedded directives.

## Dependencies
The file depends on the default GCC testsuite compile environment. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Checked diagnostics/output fragments: `dereferencing pointer 'global_ptr' to within stale stack frame`, `dereferencing pointer 'ptr' to within stale stack frame`, `use of uninitialized value 'lhs_ptr'`.
