# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/sprintf-3.c

## Purpose
This file is a GCC static analyzer regression test. The leading comment frames it as: See e.g.

## Important APIs and data structures
Defined entry points/helpers include `test_text_ok`, `test_text_oob`, `test_percent_s_ok`, `test_percent_s_oob`, `test_percent_i_ok`, `test_percent_i_oob`. The exercised APIs are ordinary calls such as `sprintf`, `test_text_ok`, `test_text_oob`, `test_percent_s_ok`, `test_percent_s_oob`, `test_percent_i_ok`, `test_percent_i_oob`; externally declared hooks including `sprintf`. Header dependencies visible in the source are `"../../gcc.dg/analyzer/analyzer-decls.h"`. Important data shapes include arrays `buf[1D]`.

## Control flow
Control is partitioned across helper routines `test_text_ok`, `test_text_oob`, `test_percent_s_ok`, `test_percent_s_oob`, `test_percent_i_ok`, `test_percent_i_oob`. The interesting path is the one that should surface or suppress `out-of-bounds` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `"../../gcc.dg/analyzer/analyzer-decls.h"`, the analyzer declaration shim `../../gcc.dg/analyzer/analyzer-decls.h`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Checked diagnostics/output fragments: `out-of-bounds`, `PR analyzer/107017`, `out-of-bounds`, `PR analyzer/107017`, `out-of-bounds`, `PR analyzer/107017`.
