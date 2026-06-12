# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/strndup-1.c

## Purpose
This file is a GCC static analyzer regression test. It concentrates on `leak of 'p'`.

## Important APIs and data structures
Defined entry points/helpers include `test_1`, `test_2`, `test_3`. The exercised APIs are ordinary calls such as `requires_nonnull`, `test_1`, `strndup`, `test_2`, `free`, `test_3`; externally declared hooks including `requires_nonnull`. Header dependencies visible in the source are `<string.h>`, `<stdlib.h>`. State is mostly carried through scalars, pointers, and temporary expressions rather than custom aggregates.

## Control flow
Control is partitioned across helper routines `test_1`, `test_2`, `test_3`. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `leak of 'p'` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `<string.h>`, `<stdlib.h>`, harness-supplied compiler flags `"-D_POSIX_C_SOURCE=200809L"`, `"-fno-exceptions"`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Additional compiler options: "-D_POSIX_C_SOURCE=200809L"; "-fno-exceptions".
- Skip conditions: "no strndup in libc" { *-*-darwin[789]* *-*-darwin10* hppa*-*-hpux* *-*-mingw* *-*-vxworks*; "requires hosted libstdc++ for stdlib free" { ! hostedlib.
- Checked diagnostics/output fragments: `leak of 'p'`, `use of possibly-NULL 'p'`, `allocated here`, `this call could return NULL`.
