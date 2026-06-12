# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/realloc-1.c

## Purpose
This file is a GCC static analyzer regression test. It concentrates on `leak of 'p'`.

## Important APIs and data structures
Defined entry points/helpers include `test_1`, `test_2`, `test_3`, `test_4`, `test_5`, `test_6`, `test_7`, `test_8`, and 2 more. The exercised APIs are ordinary calls such as `malloc`, `__alloc_size__`, `realloc`, `free`, `test_1`, `test_2`, `test_3`, `test_4`, and 8 more; GCC builtins such as `__builtin_realloc`; externally declared hooks including `malloc`, `realloc`, `free`, `foo_release`, `foo_acquire`. Header dependencies visible in the source are `"../../gcc.dg/analyzer/analyzer-decls.h"`. Important data shapes include structs `foo`, typedefs `size_t`, arrays `buf[1D]`.

## Control flow
Control is partitioned across helper routines `test_1`, `test_2`, `test_3`, `test_4`, `test_5`, `test_6`, `test_7`, `test_8`, and 2 more. Within that structure, the source uses conditional branches, explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `leak of 'p'` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `"../../gcc.dg/analyzer/analyzer-decls.h"`, the analyzer declaration shim `../../gcc.dg/analyzer/analyzer-decls.h`, harness-supplied compiler flags `"-Wno-free-nonheap-object"`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Additional compiler options: "-Wno-free-nonheap-object".
- Checked diagnostics/output fragments: `leak of 'p'`, `dereference of NULL 'q'`, `leak of 'p'`, `'realloc' of '& ?buf' which points to memory on the stack`, `'p' should have been deallocated with 'foo_release' but was deallocated with 'realloc'`, `double-'free' of 'p'`....
