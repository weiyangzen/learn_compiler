# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/ptr-subtraction-1.c

## Purpose
This file is a GCC static analyzer regression test. It concentrates on `undefined behavior when subtracting pointers \\\[CWE-469\\\] \\\[-Wanalyzer-undefined-behavior-ptrdiff\\\]`.

## Important APIs and data structures
Defined entry points/helpers include `test_invalid_sub_addrs_of_locals`, `test_valid_sub_addrs_within_array`, `test_invalid_sub_addrs_within_arrays`, `test_invalid_sub_addrs_between_heap_allocs`, `test_invalid_calc_of_array_size`. The exercised APIs are ordinary calls such as `test_invalid_sub_addrs_of_locals`, `test_valid_sub_addrs_within_array`, `test_invalid_sub_addrs_within_arrays`, `test_invalid_sub_addrs_between_heap_allocs`, `test_invalid_calc_of_array_size`; GCC builtins such as `__builtin_malloc`, `__builtin_free`. Header dependencies visible in the source are `<stddef.h>`. Important data shapes include arrays `a[1D]`, `b[1D]`, `arr[1D]`.

## Control flow
Control is partitioned across helper routines `test_invalid_sub_addrs_of_locals`, `test_valid_sub_addrs_within_array`, `test_invalid_sub_addrs_within_arrays`, `test_invalid_sub_addrs_between_heap_allocs`, `test_invalid_calc_of_array_size`. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `undefined behavior when subtracting pointers \\\[CWE-469\\\] \\\[-Wanalyzer-undefined-behavior-ptrdiff\\\]` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `<stddef.h>`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Checked diagnostics/output fragments: `undefined behavior when subtracting pointers \\\[CWE-469\\\] \\\[-Wanalyzer-undefined-behavior-ptrdiff\\\]`, `undefined behavior when subtracting pointers`, `undefined behavior when subtracting pointers`, `undefined behavior when subtracting pointers`, `underlying object for left-hand side of subtraction created here`, `underlying object for right-hand side of subtraction created here`....
