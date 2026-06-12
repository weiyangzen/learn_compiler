# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/sprintf-2.c

## Purpose
This file is a GCC static analyzer regression test. The leading comment frames it as: See e.g.

## Important APIs and data structures
Defined entry points/helpers include `test_passthrough`, `test_known`, `test_null_dst`, `test_null_fmt`, `test_uninit_dst`, `test_uninit_fmt_ptr`, `test_strlen_1`. The exercised APIs are ordinary calls such as `sprintf`, `nonnull`, `test_passthrough`, `test_known`, `test_null_dst`, `test_null_fmt`, `test_uninit_dst`, `test_uninit_fmt_ptr`, and 2 more; GCC builtins such as `__builtin_strlen`; externally declared hooks including `sprintf`. Header dependencies visible in the source are `"../../gcc.dg/analyzer/analyzer-decls.h"`. Important data shapes include arrays `buf[1D]`.

## Control flow
Control is partitioned across helper routines `test_passthrough`, `test_known`, `test_null_dst`, `test_null_fmt`, `test_uninit_dst`, `test_uninit_fmt_ptr`, `test_strlen_1`. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `use of NULL where non-null expected` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `"../../gcc.dg/analyzer/analyzer-decls.h"`, the analyzer declaration shim `../../gcc.dg/analyzer/analyzer-decls.h`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Checked diagnostics/output fragments: `use of NULL where non-null expected`, `use of NULL where non-null expected`, `use of uninitialized value 'dst'`, `use of uninitialized value 'fmt'`, `UNKNOWN`.
