# Research: sources/gcc/gcc/testsuite/c-c++-common/tsan/sleep_sync.c

## Purpose
- ThreadSanitizer-focused test covering either runtime race detection, instrumentation placement, or sanitizer-specific macro handling in GCC's common testsuite.

## Important APIs/data structures
- `Functions`: MySleep, Thread, main.

## Control flow
- `main` is present and the test outcome comes from its local scalar/vector operations and explicit abort checks.
- `Internal flow`: `Thread` -> MySleep.

## Dependencies
- `Direct dependencies`: system headers `pthread.h, unistd.h`, scoped local includes `sources/gcc/gcc/testsuite/c-c++-common/tsan/tsan_barrier.h`, compiler options `dg-additional-options "-ldl"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 5 expected runtime output pattern(s), an expected failing outcome.
- TSAN cases integrate with GCC's thread-sanitizer lowering and, for runtime tests, the libtsan reporting format that the `dg-output` directives regex-match.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.
- The file is tightly coupled to neighboring fragments through `#include` composition, so renaming macros or changing table/type contracts can break multiple generated translation units at once.
- Concurrency cases can expose timing-dependent failures, which is why several TSAN tests add barriers, sleeps, or invisible synchronization to make the race deterministic enough for the harness.

## Test/build signals
- `Mode`: `dg-do unspecified` with 37 source line(s) in this file.
- `Options`: dg-additional-options "-ldl".
- `Harness signals`: 5 `dg-output` expectation(s), `dg-shouldfail` is set.
