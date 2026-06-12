# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/use-after-free-3.c

## Purpose
This file is a GCC static analyzer regression test. It concentrates on `use after 'free' of 'ptr'`.

## Important APIs and data structures
Defined entry points/helpers include `test_1`. The exercised APIs are ordinary calls such as `test_1`, `malloc`, `free`. Header dependencies visible in the source are `<stdlib.h>`. State is mostly carried through scalars, pointers, and temporary expressions rather than custom aggregates.

## Control flow
Control is partitioned across helper routines `test_1`. Within that structure, the source uses conditional branches, explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `use after 'free' of 'ptr'` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `<stdlib.h>`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Skip conditions: "requires hosted libstdc++ for stdlib malloc" { ! hostedlib.
- Checked diagnostics/output fragments: `use after 'free' of 'ptr'`.
