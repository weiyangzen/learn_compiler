# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-1.c

## Purpose
- 64-bit vs 32-bit longs matter causes too much of a headache.

## Important APIs/data structures
- `Functions`: main.
- `Low-level hooks`: builtins __builtin_inf, __builtin_nan.

## Control flow
- `main` is present and the test outcome comes from its local scalar/vector operations and explicit abort checks.

## Dependencies
- `Direct dependencies`: system headers `limits.h`, scoped local includes `sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast.h`, compiler options `dg-options "-fsanitize=float-cast-overflow -Wno-overflow", dg-additional-options "-ffloat-store" { target { ia32 } }, dg-additional-options "-mieee" { target { { alpha*-*-* } || { sh*-*-* } } }`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 112 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.
- The file is tightly coupled to neighboring fragments through `#include` composition, so renaming macros or changing table/type contracts can break multiple generated translation units at once.

## Test/build signals
- `Mode`: `dg-do run` with 206 source line(s) in this file.
- `Options`: dg-options "-fsanitize=float-cast-overflow -Wno-overflow", dg-additional-options "-ffloat-store" { target { ia32 } }, dg-additional-options "-mieee" { target { { alpha*-*-* } || { sh*-*-* } } }.
- `Harness signals`: 112 `dg-output` expectation(s).
