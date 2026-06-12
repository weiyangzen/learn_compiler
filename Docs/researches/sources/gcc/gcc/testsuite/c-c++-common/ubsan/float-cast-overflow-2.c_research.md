# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-2.c

## Purpose
- UBSan test case focused on `float-cast-overflow` behavior. The file drives GCC to either emit runtime diagnostics, traps, or optimized instrumentation patterns for a narrowly scoped undefined-behavior scenario.

## Important APIs/data structures
- `Functions`: main.
- `Low-level hooks`: builtins __builtin_inf, __builtin_nan.

## Control flow
- `main` is present and the test outcome comes from its local scalar/vector operations and explicit abort checks.

## Dependencies
- `Direct dependencies`: scoped local includes `sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast.h`, effective-target requirements `dg-require-effective-target int128`, compiler options `dg-options "-fsanitize=float-cast-overflow -Wno-overflow"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 41 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.
- The file is tightly coupled to neighboring fragments through `#include` composition, so renaming macros or changing table/type contracts can break multiple generated translation units at once.
- Target gating matters here; the test intentionally assumes specific sanitizer support, vector widths, `strub` availability, or optimization levels and may fail spuriously outside those conditions.

## Test/build signals
- `Mode`: `dg-do run` with 74 source line(s) in this file.
- `Options`: dg-options "-fsanitize=float-cast-overflow -Wno-overflow".
- `Target requirements`: dg-require-effective-target int128.
- `Harness signals`: 41 `dg-output` expectation(s).
