# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/setjmp-5.c

## Purpose
This file is a GCC static analyzer regression test. It concentrates on `'longjmp' called after enclosing function of 'setjmp' has returned`.

## Important APIs and data structures
Defined entry points/helpers include `inner`, `outer`. The exercised APIs are ordinary calls such as `inner`, `SETJMP`, `outer`, `longjmp`, `at`. Header dependencies visible in the source are `"../../gcc.dg/analyzer/test-setjmp.h"`, `<stddef.h>`, `"../../gcc.dg/analyzer/analyzer-decls.h"`. State is mostly carried through scalars, pointers, and temporary expressions rather than custom aggregates.

## Control flow
Control is partitioned across helper routines `inner`, `outer`. Within that structure, the source uses nonlocal jump semantics to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `'longjmp' called after enclosing function of 'setjmp' has returned` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `"../../gcc.dg/analyzer/test-setjmp.h"`, `<stddef.h>`, `"../../gcc.dg/analyzer/analyzer-decls.h"`, the analyzer declaration shim `../../gcc.dg/analyzer/analyzer-decls.h`, harness-supplied compiler flags `"-fdiagnostics-show-line-numbers -fdiagnostics-path-format=inline-events -fdiagnostics-show-caret"`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Additional compiler options: "-fdiagnostics-show-line-numbers -fdiagnostics-path-format=inline-events -fdiagnostics-show-caret".
- Checked diagnostics/output fragments: `'longjmp' called after enclosing function of 'setjmp' has returned`.
