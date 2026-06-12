# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/stdarg-pr111289-int.c

## Purpose
This file is a GCC static analyzer regression test for `pr111289`. It concentrates on `promoted to 'int'`.

## Important APIs and data structures
Defined entry points/helpers include `test_1`, `call_test_1`, `test_2`, `call_test_2`, `test_3`, `call_test_3`. The exercised APIs are ordinary calls such as `openat`, `test_1`, `va_start`, `va_arg`, `va_end`, `call_test_1`, `test_2`, `call_test_2`, and 2 more; externally declared hooks including `openat`. Header dependencies visible in the source are `<stdarg.h>`, `<stdint.h>`. Important data shapes include typedefs `mode_t`.

## Control flow
Control is partitioned across helper routines `test_1`, `call_test_1`, `test_2`, `call_test_2`, `test_3`, `call_test_3`. The interesting path is the one that should surface or suppress `promoted to 'int'` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `<stdarg.h>`, `<stdint.h>`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Checked diagnostics/output fragments: `promoted to 'int'`, `'va_arg' expected 'long long int' but received 'int' for variadic argument 1 of 'arg'`, `-Wanalyzer-va-arg-type-mismatch`.
