# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/strcpy-2.c

## Purpose
This file is a GCC static analyzer regression test. It concentrates on `track 's': no`.

## Important APIs and data structures
Defined entry points/helpers include `test_1`, `test_2`. The exercised APIs are ordinary calls such as `test_1`, `test_2`; GCC builtins such as `__builtin_strcpy`. Header dependencies visible in the source are `"analyzer-decls.h"`. Important data shapes include structs `S`, `that`, arrays `buf[1D]`.

## Control flow
Control is partitioned across helper routines `test_1`, `test_2`. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `track 's': no` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `"analyzer-decls.h"`, harness-supplied compiler flags `"-fdump-analyzer-untracked"`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Additional compiler options: "-fdump-analyzer-untracked".
- Checked diagnostics/output fragments: `track 's': no`, `track 's': yes`.
