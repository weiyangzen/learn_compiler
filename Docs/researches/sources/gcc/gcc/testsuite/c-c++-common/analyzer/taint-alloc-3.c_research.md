# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/taint-alloc-3.c

## Purpose
This file is a GCC static analyzer regression test. It concentrates on `use of attacker-controlled value 'sz' as allocation size without upper-bounds checking`.

## Important APIs and data structures
The file does not define a full function body and instead contributes a fragment or declaration-oriented test payload. The exercised APIs are ordinary calls such as `test_1`, `malloc`. Header dependencies visible in the source are `"analyzer-decls.h"`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`. State is mostly carried through scalars, pointers, and temporary expressions rather than custom aggregates.

## Control flow
Control flow is supplied by the including translation unit or by the testsuite harness rather than by a standalone function in this file. The interesting path is the one that should surface or suppress `use of attacker-controlled value 'sz' as allocation size without upper-bounds checking` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `"analyzer-decls.h"`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Skip conditions: "requires hosted libstdc++ for stdlib malloc" { ! hostedlib.
- Checked diagnostics/output fragments: `use of attacker-controlled value 'sz' as allocation size without upper-bounds checking`, `warning`, `\\(1\\) function 'test_1' marked with '__attribute__\\(\\(tainted_args\\)\\)'`, `\\(\[0-9\]+\\) use of attacker-controlled value 'sz' as allocation size without upper-bounds checking`, `final event`.
