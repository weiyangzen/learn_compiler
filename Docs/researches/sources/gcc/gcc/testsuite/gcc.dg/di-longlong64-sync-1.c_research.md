# Research: sources/gcc/gcc/testsuite/gcc.dg/di-longlong64-sync-1.c

## Purpose
Test basic functionality of the intrinsics.  The operations should Based on ia64-sync-[12].c, but 1) long on ARM is 32 bit so use long long

## Important APIs/Data Structures
- Functions/helpers: do_noret_di, __sync_val_compare_and_swap, __sync_bool_compare_and_swap, __sync_lock_test_and_set, __sync_lock_release, __sync_fetch_and_add, __sync_fetch_and_sub, __sync_fetch_and_and, __sync_fetch_and_or, __sync_fetch_and_xor, and 10 more

## Control Flow
No runtime path. The translation unit is compiled solely so DejaGnu can match the expected warnings/errors/messages attached to specific declarations or expressions.

## Dependencies
- DejaGnu mode: run }.
- Compiler options: -std=gnu99, -march=pentium.
- Effective-target requirements: sync_long_long_runtime.

## Integration Points
- Exercises generic GCC testsuite harness behavior or diagnostic formatting outside the DFP-specific subtree.

## Risks
- Diagnostic-text or diagnostic-location drift can fail the test even when the compiler still rejects or accepts the construct correctly.
- Because many files encode standards-mode behavior, a change in feature gating can silently flip an expected warning into an error or vice versa.

## Test/Build Signals
- Harness action: run }.
- Active options: -std=gnu99, -march=pentium.
- Requires sync_long_long_runtime.
- Diagnostics encoded in source: 2 expected message annotation(s).
- Runtime success is encoded as reaching program exit without `__builtin_abort`/`abort`.
