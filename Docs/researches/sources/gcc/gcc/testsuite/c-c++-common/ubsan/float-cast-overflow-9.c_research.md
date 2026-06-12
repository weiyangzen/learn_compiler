# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-9.c

## Purpose
- __float80

## Important APIs/data structures
- `Preprocessor role`: delegates into sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-8.c rather than defining its own standalone runtime entry points.

## Control flow
- No standalone control flow lives in this file; after preprocessing, `float-cast-overflow-8.c` contributes main.

## Dependencies
- `Direct dependencies`: scoped local includes `sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-8.c`, compiler options `dg-options "-fsanitize=float-cast-overflow -fsanitize-recover=float-cast-overflow -DUSE_FLOAT80 -DUSE_FLOAT128", dg-additional-options "-DUSE_INT128" { target int128 }`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 26 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.
- The file is tightly coupled to neighboring fragments through `#include` composition, so renaming macros or changing table/type contracts can break multiple generated translation units at once.
- Target gating matters here; the test intentionally assumes specific sanitizer support, vector widths, `strub` availability, or optimization levels and may fail spuriously outside those conditions.

## Test/build signals
- `Mode`: `dg-do run` with 36 source line(s) in this file.
- `Options`: dg-options "-fsanitize=float-cast-overflow -fsanitize-recover=float-cast-overflow -DUSE_FLOAT80 -DUSE_FLOAT128", dg-additional-options "-DUSE_INT128" { target int128 }.
- `Skip logic`: dg-skip-if "" { ! run_expensive_tests } { "*" } { "-O2" }.
- `Harness signals`: 26 `dg-output` expectation(s).
