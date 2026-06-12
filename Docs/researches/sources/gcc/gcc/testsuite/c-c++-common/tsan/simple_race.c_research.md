# Research: sources/gcc/gcc/testsuite/c-c++-common/tsan/simple_race.c

## Purpose
- ThreadSanitizer-focused test covering either runtime race detection, instrumentation placement, or sanitizer-specific macro handling in GCC's common testsuite.

## Important APIs/data structures
- `Functions`: delay, main, Thread1, Thread2, main_1.
- `Low-level hooks`: macros MAX_ITERATIONS_NUMBER, SLEEP_STEP.

## Control flow
- `main` drives the test and directly calls main_1.
- `Internal flow`: `Thread1` -> delay; `main_1` spawns worker threads.

## Dependencies
- `Direct dependencies`: system headers `pthread.h, unistd.h`, scoped local includes `sources/gcc/gcc/testsuite/c-c++-common/tsan/tsan_barrier.h`, compiler options `dg-additional-options "-ldl"`, target environment overrides `dg-set-target-env-var TSAN_OPTIONS "halt_on_error=1"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 1 expected runtime output pattern(s), an expected failing outcome.
- TSAN cases integrate with GCC's thread-sanitizer lowering and, for runtime tests, the libtsan reporting format that the `dg-output` directives regex-match.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.
- The file is tightly coupled to neighboring fragments through `#include` composition, so renaming macros or changing table/type contracts can break multiple generated translation units at once.
- Concurrency cases can expose timing-dependent failures, which is why several TSAN tests add barriers, sleeps, or invisible synchronization to make the race deterministic enough for the harness.

## Test/build signals
- `Mode`: `dg-do unspecified` with 56 source line(s) in this file.
- `Options`: dg-additional-options "-ldl".
- `Environment`: dg-set-target-env-var TSAN_OPTIONS "halt_on_error=1".
- `Harness signals`: 1 `dg-output` expectation(s), `dg-shouldfail` is set.
