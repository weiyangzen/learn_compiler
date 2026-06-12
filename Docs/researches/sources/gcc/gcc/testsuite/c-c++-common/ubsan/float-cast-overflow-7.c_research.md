# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-7.c

## Purpose
- FIXME: When _DecimalXX <-> {signed, unsigned} __int128 conversions are supported, -DBROKEN_DECIMAL_INT128 can be removed.

## Important APIs/data structures
- `Functions`: main.
- `Low-level hooks`: macros USE_FLT_DBL_LDBL, USE_INT128, USE_FLOAT80, USE_FLOAT128, TEST, TESTS.

## Control flow
- `main` is present and the test outcome comes from its local scalar/vector operations and explicit abort checks.

## Dependencies
- `Direct dependencies`: scoped local includes `sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-7.h`, compiler options `dg-options "-fsanitize=float-cast-overflow -fno-sanitize-recover=float-cast-overflow", dg-additional-options "-DUSE_DFP -DBROKEN_DECIMAL_INT128" { target dfp }`.

## Integration points
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.
- The file is tightly coupled to neighboring fragments through `#include` composition, so renaming macros or changing table/type contracts can break multiple generated translation units at once.
- Target gating matters here; the test intentionally assumes specific sanitizer support, vector widths, `strub` availability, or optimization levels and may fail spuriously outside those conditions.

## Test/build signals
- `Mode`: `dg-do run` with 197 source line(s) in this file.
- `Options`: dg-options "-fsanitize=float-cast-overflow -fno-sanitize-recover=float-cast-overflow", dg-additional-options "-DUSE_DFP -DBROKEN_DECIMAL_INT128" { target dfp }.
- `Skip logic`: dg-skip-if "" { ! run_expensive_tests } { "*" } { "-O2" }.
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
