# Research: sources/gcc/gcc/testsuite/gcc.target/arc/builtin_arc_aligned-3.c

## Purpose
This file is a focused ARC backend regression. Top comment context: none.

## Important APIs/data structures
Named functions or wrappers include abort, aligned, somefunc, some_alloc_1, some_alloc_2, main, __builtin_arc_aligned. Typedef surface includes c, inner. File-scope objects that shape the test include inner_t.

## Control flow
Control flow is driven by a small runtime oracle: helper functions build or transform vectors, `main` or a test wrapper iterates over results, and any semantic mismatch terminates through `abort()`. The visible callable surface is abort, aligned, somefunc, some_alloc_1, some_alloc_2, main, __builtin_arc_aligned.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks. Runtime variants rely on libc `abort()` as the failure signal observed by the harness.

## Integration points
Integration is between reduced ARC-specific C or assembly patterns and the backend passes responsible for combines, hazards, instruction length, and subtarget feature selection.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. ARC hazard, branch, and compact-encoding tests are particularly vulnerable to scheduler or combine regressions.

## Test/build signals
`dg-do`: run. `dg-options`: "-O". Primary signal: the file must compile, run, and avoid `abort()` on the target runtime harness.
