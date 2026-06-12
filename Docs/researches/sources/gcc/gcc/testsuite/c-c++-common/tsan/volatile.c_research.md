# Research: sources/gcc/gcc/testsuite/c-c++-common/tsan/volatile.c

## Purpose
- ThreadSanitizer-focused test covering either runtime race detection, instrumentation placement, or sanitizer-specific macro handling in GCC's common testsuite.

## Important APIs/data structures
- `Functions`: __tsan_volatile_read4, __tsan_volatile_write4, __tsan_volatile_read8, __tsan_volatile_write8, check, main.
- `Low-level hooks`: attributes no_sanitize_thread.

## Control flow
- `main` drives the test and directly calls check.
- `Internal flow`: helper routines such as __tsan_volatile_read4, __tsan_volatile_write4, __tsan_volatile_read8, __tsan_volatile_write8, check encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: system headers `assert.h, stdint.h, stdio.h`, compiler options `dg-options "--param=tsan-distinguish-volatile=1 -fdump-tree-optimized"`.

## Integration points
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- TSAN cases integrate with GCC's thread-sanitizer lowering and, for runtime tests, the libtsan reporting format that the `dg-output` directives regex-match.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.

## Test/build signals
- `Mode`: `dg-do unspecified` with 68 source line(s) in this file.
- `Options`: dg-options "--param=tsan-distinguish-volatile=1 -fdump-tree-optimized".
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
