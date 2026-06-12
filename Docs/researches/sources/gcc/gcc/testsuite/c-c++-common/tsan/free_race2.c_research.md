# Research: sources/gcc/gcc/testsuite/c-c++-common/tsan/free_race2.c

## Purpose
- ThreadSanitizer-focused test covering either runtime race detection, instrumentation placement, or sanitizer-specific macro handling in GCC's common testsuite.

## Important APIs/data structures
- `Functions`: foo, bar, main.
- `Low-level hooks`: attributes noinline.

## Control flow
- `main` drives the test and directly calls foo, bar.
- `Internal flow`: helper routines such as foo, bar encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: system headers `stdlib.h`, compiler options `dg-additional-options "-fno-ipa-modref"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 8 expected runtime output pattern(s), an expected failing outcome.
- TSAN cases integrate with GCC's thread-sanitizer lowering and, for runtime tests, the libtsan reporting format that the `dg-output` directives regex-match.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.

## Test/build signals
- `Mode`: `dg-do unspecified` with 30 source line(s) in this file.
- `Options`: dg-additional-options "-fno-ipa-modref".
- `Harness signals`: 8 `dg-output` expectation(s), `dg-shouldfail` is set.
