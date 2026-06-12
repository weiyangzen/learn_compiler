# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/strtok-1.c

## Purpose
This file is a GCC static analyzer regression test. It concentrates on `use of NULL where non-null expected`.

## Important APIs and data structures
Defined entry points/helpers include `test_passthrough`, `test_null_str`, `test_null_delim`, `test_write_to_literal`, `test_unterminated_str`, `test_unterminated_delimstr`, `test_use_after_free_via_null_2`. The exercised APIs are ordinary calls such as `strtok`, `nonnull`, `test_passthrough`, `test_null_str`, `test_null_delim`, `test_write_to_literal`, `test_unterminated_str`, `test_unterminated_delimstr`, and 1 more; GCC builtins such as `__builtin_free`, `__builtin_strlen`; externally declared hooks including `strtok`. Header dependencies visible in the source are `"../../gcc.dg/analyzer/analyzer-decls.h"`. Important data shapes include typedefs `size_t`, arrays `str[1D]`, `delim[1D]`.

## Control flow
Control is partitioned across helper routines `test_passthrough`, `test_null_str`, `test_null_delim`, `test_write_to_literal`, `test_unterminated_str`, `test_unterminated_delimstr`, `test_use_after_free_via_null_2`. Within that structure, the source uses conditional branches, explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `use of NULL where non-null expected` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `"../../gcc.dg/analyzer/analyzer-decls.h"`, the analyzer declaration shim `../../gcc.dg/analyzer/analyzer-decls.h`, harness-supplied compiler flags `"-fpermissive" { target c++`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Additional compiler options: "-fpermissive" { target c++.
- Checked diagnostics/output fragments: `use of NULL where non-null expected`, `write to string literal`, `initializer-string for '\[^\n\]*' is too long`, `stack-based buffer over-read`, `initializer-string for '\[^\n\]*' is too long`, `stack-based buffer over-read`....
