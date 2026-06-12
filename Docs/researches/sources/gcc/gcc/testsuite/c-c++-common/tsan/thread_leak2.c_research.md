# Research: sources/gcc/gcc/testsuite/c-c++-common/tsan/thread_leak2.c

## Purpose
- -fno-unroll-loops help to avoid ThreadSanitizer reporting multi-times message for pthread_create at difference calling addresses.

## Important APIs/data structures
- `Functions`: Thread, main.

## Control flow
- `main` is present and the test outcome comes from its local scalar/vector operations and explicit abort checks.
- `Internal flow`: helper routines such as Thread encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: system headers `pthread.h, unistd.h`, compiler options `dg-additional-options "-fno-unroll-loops" { target { powerpc*-*-* } }`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 2 expected runtime output pattern(s), an expected failing outcome.
- TSAN cases integrate with GCC's thread-sanitizer lowering and, for runtime tests, the libtsan reporting format that the `dg-output` directives regex-match.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.
- Concurrency cases can expose timing-dependent failures, which is why several TSAN tests add barriers, sleeps, or invisible synchronization to make the race deterministic enough for the harness.

## Test/build signals
- `Mode`: `dg-do unspecified` with 26 source line(s) in this file.
- `Options`: dg-additional-options "-fno-unroll-loops" { target { powerpc*-*-* } }.
- `Harness signals`: 2 `dg-output` expectation(s), `dg-shouldfail` is set.
