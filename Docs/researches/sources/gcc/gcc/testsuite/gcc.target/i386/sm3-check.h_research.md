# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sm3-check.h

## Purpose
This header is the shared runtime harness for SM3 intrinsic tests. It centralizes CPU feature gating, test entry, and a rotate helper used by scalar reference implementations.

## Important APIs/Data Structures
The main APIs are `rol32`, `do_test`, and `main`. It depends on `m128-check.h` for union types and comparison helpers used by source files including this header.

## Control Flow
Including source files define a static `sm3_test`. `main` checks `__builtin_cpu_supports("sm3")`; if true it calls `do_test`, which is marked `noinline` and forwards to `sm3_test`. Optional `DEBUG` prints `PASSED` or `SKIPPED`.

## Dependencies
The header includes `<stdlib.h>` and `m128-check.h`. It assumes the including translation unit provides `sm3_test`.

## Integration Points
This file binds multiple SM3 semantic tests into a uniform runnable pattern and ensures they skip cleanly on unsupported hosts.

## Risks
`rol32` computes `count = n % 32` but then uses `n` instead of `count` in the shifts; in these tests the supplied rotate counts are fixed valid values, so the helper still behaves as intended, but the implementation is subtly inconsistent. As a shared harness, any bug here affects every SM3 runtime test.

## Test/Build Signals
Success signal is host-gated execution of `sm3_test` with no aborts. On unsupported hosts the harness returns success after skipping.
