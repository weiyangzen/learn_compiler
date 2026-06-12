# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/strstr-1.c

## Purpose
This file is a GCC static analyzer regression test. The leading comment frames it as: See e.g.

## Important APIs and data structures
Defined entry points/helpers include `test_passthrough`, `test_NULL_str`, `test_unterminated_str`, `test_uninitialized_str`, `test_NULL_substr`, `test_unterminated_substr`, `test_uninitialized_substr`. The exercised APIs are ordinary calls such as `strstr`, `test_passthrough`, `test_NULL_str`, `test_unterminated_str`, `test_uninitialized_str`, `test_NULL_substr`, `test_unterminated_substr`, `test_uninitialized_substr`; externally declared hooks including `strstr`. Header dependencies visible in the source are `"../../gcc.dg/analyzer/analyzer-decls.h"`. Important data shapes include arrays `str[1D]`, `substr[1D]`.

## Control flow
Control is partitioned across helper routines `test_passthrough`, `test_NULL_str`, `test_unterminated_str`, `test_uninitialized_str`, `test_NULL_substr`, `test_unterminated_substr`, `test_uninitialized_substr`. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `use of NULL where non-null expected` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `"../../gcc.dg/analyzer/analyzer-decls.h"`, the analyzer declaration shim `../../gcc.dg/analyzer/analyzer-decls.h`, harness-supplied compiler flags `"-fpermissive" { target c++`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Additional compiler options: "-fpermissive" { target c++.
- Checked diagnostics/output fragments: `use of NULL where non-null expected`, `initializer-string for '\[^\n\]*' is too long`, `stack-based buffer over-read`, `use of uninitialized value 'str\\\[0\\\]'`, `use of NULL where non-null expected`, `initializer-string for '\[^\n\]*' is too long`....
