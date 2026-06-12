# Research: sources/gcc/gcc/testsuite/c-c++-common/tsan/tsan_barrier.h

## Purpose
- TSAN-invisible barriers. Link with -ldl.

## Important APIs/data structures
- `Functions`: barrier_init.

## Control flow
- `Internal flow`: helper routines such as barrier_init encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: system headers `pthread.h, dlfcn.h`.

## Integration points
- `Include graph`: reused by sources/gcc/gcc/testsuite/c-c++-common/tsan/atomic_stack.c, sources/gcc/gcc/testsuite/c-c++-common/tsan/bitfield_race.c, sources/gcc/gcc/testsuite/c-c++-common/tsan/fd_pipe_race.c, sources/gcc/gcc/testsuite/c-c++-common/tsan/mutexset1.c, sources/gcc/gcc/testsuite/c-c++-common/tsan/pr65400-1.c, sources/gcc/gcc/testsuite/c-c++-common/tsan/pr65400-3.c, and 9 more, so edits here fan out across multiple translation units in this work item.
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- TSAN cases integrate with GCC's thread-sanitizer lowering and, for runtime tests, the libtsan reporting format that the `dg-output` directives regex-match.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.
- The file is tightly coupled to neighboring fragments through `#include` composition, so renaming macros or changing table/type contracts can break multiple generated translation units at once.
- Concurrency cases can expose timing-dependent failures, which is why several TSAN tests add barriers, sleeps, or invisible synchronization to make the race deterministic enough for the harness.

## Test/build signals
- `Mode`: `dg-do unspecified` with 15 source line(s) in this file.
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
