# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/stdatomic-flag-2.c

## Purpose
This runtime test validates the special `atomic_flag` API, including initialization, test-and-set semantics, clear semantics, and lock-free status. The `stdatomic-flag-2.c` variant focuses on parenthesized out-of-line calls.

## Important APIs/Data Structures
- ``atomic_flag a = ATOMIC_FLAG_INIT`.`
- ``atomic_flag_test_and_set[_explicit]`, `atomic_flag_clear[_explicit]`, and `atomic_is_lock_free`.`
- `The calls are written as parenthesized out-of-line calls.`

## Control Flow
`main` first asserts that the flag implementation is lock-free, then steps through a sequence of set and clear operations under relaxed, acq_rel, and seq_cst ordering. It checks both returned prior state and resulting stored state after each transition.

## Dependencies
Headers/modules used directly: `<stdatomic.h>` Important harness options: `dg-options "-std=c11 -pedantic-errors" `.

## Integration Points
`atomic_flag` has a distinct standard API and often distinct lowering paths from typed atomics, so this file covers a separate integration point in GCC's atomic support. The opening source comment frames the testcase as: Test atomic_flag routines for existence and execution.  Out-of-line function calls..

## Risks
Because `atomic_flag` is specified as always lock-free at the API level on many targets, any mismatch in header exposure or runtime lowering is significant. The parenthesized variant also guards against macro-call edge cases.

## Test/Build Signals
The primary harness mode is `dg-do run `.
