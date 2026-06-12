# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/ptr-subtraction-2.c

## Purpose
This file is a GCC static analyzer regression test. It concentrates on `TRUE`.

## Important APIs and data structures
Defined entry points/helpers include `ptrdiff_hidden_from_optimizer`, `test_concrete`, `test_symbolic`. The exercised APIs are ordinary calls such as `ptrdiff_hidden_from_optimizer`, `test_concrete`, `__analyzer_eval`, `test_symbolic`. Header dependencies visible in the source are `"analyzer-decls.h"`. Important data shapes include typedefs `ptrdiff_t`, `size_t`.

## Control flow
Control is partitioned across helper routines `ptrdiff_hidden_from_optimizer`, `test_concrete`, `test_symbolic`. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `TRUE` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `"analyzer-decls.h"`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Checked diagnostics/output fragments: `TRUE`, `TRUE`.
