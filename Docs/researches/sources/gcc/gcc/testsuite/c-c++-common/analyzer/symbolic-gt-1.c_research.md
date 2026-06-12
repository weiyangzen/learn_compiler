# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/symbolic-gt-1.c

## Purpose
This file is a GCC static analyzer regression test. It concentrates on `TRUE`.

## Important APIs and data structures
Defined entry points/helpers include `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `test7`, `test8`, and 2 more. The exercised APIs are ordinary calls such as `test1`, `__analyzer_eval`, `test2`, `test3`, `test4`, `test5`, `test6`, `test7`, and 3 more. Header dependencies visible in the source are `<string.h>`, `"analyzer-decls.h"`. State is mostly carried through scalars, pointers, and temporary expressions rather than custom aggregates.

## Control flow
Control is partitioned across helper routines `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `test7`, `test8`, and 2 more. The interesting path is the one that should surface or suppress `TRUE` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `<string.h>`, `"analyzer-decls.h"`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Checked diagnostics/output fragments: `TRUE`, `TRUE`, `TRUE`, `UNKNOWN`, `UNKNOWN`, `UNKNOWN`....
