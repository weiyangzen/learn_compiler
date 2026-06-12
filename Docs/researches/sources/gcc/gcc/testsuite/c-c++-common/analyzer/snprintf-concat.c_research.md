# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/snprintf-concat.c

## Purpose
This file is a GCC static analyzer regression test. It concentrates on `leak of 'p'`.

## Important APIs and data structures
Defined entry points/helpers include `test_1`, `test_2`. The exercised APIs are ordinary calls such as `strlen`, `__nonnull__`, `malloc`, `__alloc_size__`, `snprintf`, `test_1`, `test_2`; externally declared hooks including `strlen`, `malloc`, `snprintf`. Header dependencies visible in the source are `"../../gcc.dg/analyzer/analyzer-decls.h"`. Important data shapes include typedefs `size_t`.

## Control flow
Control is partitioned across helper routines `test_1`, `test_2`. Within that structure, the source uses conditional branches, explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `leak of 'p'` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `"../../gcc.dg/analyzer/analyzer-decls.h"`, the analyzer declaration shim `../../gcc.dg/analyzer/analyzer-decls.h`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Checked diagnostics/output fragments: `leak of 'p'`, `PR 107017`, `allocated here`, `PR 107017`.
