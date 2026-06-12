# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/strlen-pr123085.c

## Purpose
This file is a GCC static analyzer regression test for `pr123085`. It concentrates on `buffer over-read`.

## Important APIs and data structures
Defined entry points/helpers include `bug`, `main`. The exercised APIs are ordinary calls such as `bug`, `main`; GCC builtins such as `__builtin_strlen`. State is mostly carried through scalars, pointers, and temporary expressions rather than custom aggregates.

## Control flow
Control enters through `main` and drives the test scenario directly. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `buffer over-read` according to the embedded directives.

## Dependencies
The file depends on the default GCC testsuite compile environment. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Checked diagnostics/output fragments: `buffer over-read`.
