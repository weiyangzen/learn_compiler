# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-8.c

## Purpose
- float

## Important APIs/data structures
- `Functions`: main.
- `Low-level hooks`: macros TEST, TESTS.

## Control flow
- `main` is present and the test outcome comes from its local scalar/vector operations and explicit abort checks.

## Dependencies
- `Direct dependencies`: scoped local includes `sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-7.h`, compiler options `dg-options "-fsanitize=float-cast-overflow -DUSE_FLT_DBL_LDBL", dg-additional-options "-DUSE_INT128" { target int128 }`.

## Integration points
- `Include graph`: reused by sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-10.c, sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-9.c, so edits here fan out across multiple translation units in this work item.
- `DejaGnu integration`: the file is wired into testsuite verdicts through 39 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.
- The file is tightly coupled to neighboring fragments through `#include` composition, so renaming macros or changing table/type contracts can break multiple generated translation units at once.
- Target gating matters here; the test intentionally assumes specific sanitizer support, vector widths, `strub` availability, or optimization levels and may fail spuriously outside those conditions.

## Test/build signals
- `Mode`: `dg-do run` with 144 source line(s) in this file.
- `Options`: dg-options "-fsanitize=float-cast-overflow -DUSE_FLT_DBL_LDBL", dg-additional-options "-DUSE_INT128" { target int128 }.
- `Skip logic`: dg-skip-if "" { ! run_expensive_tests } { "*" } { "-O2" }.
- `Harness signals`: 39 `dg-output` expectation(s).
