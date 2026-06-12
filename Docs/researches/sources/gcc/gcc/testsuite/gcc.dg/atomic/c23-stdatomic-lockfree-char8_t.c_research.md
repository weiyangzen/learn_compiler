# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/c23-stdatomic-lockfree-char8_t.c

## Purpose
This runtime C23 test verifies that the new `char8_t` lock-free macro agrees with runtime lock-free queries on the corresponding atomic types. It checks both the raw `_Atomic __CHAR8_TYPE__` spelling and the standard typedef `atomic_char8_t`.

## Important APIs/Data Structures
- ``ATOMIC_CHAR8_T_LOCK_FREE` macro and `atomic_is_lock_free`.`
- `_Atomic `__CHAR8_TYPE__` object `ac8a` and typedef-based `atomic_char8_t ac8t`.`
- `Macro `CHECK_TYPE` that enforces consistency between the macro value and runtime query results.`

## Control Flow
`main` runs `CHECK_TYPE`, which normalizes the allowed macro values to 0/1/2 and checks that `atomic_is_lock_free` returns results consistent with the macro's promise. Any inconsistent combination aborts.

## Dependencies
Headers/modules used directly: `<stdatomic.h>`, `<stdint.h>` Important harness options: `dg-options "-std=c23 -pedantic-errors" `.

## Integration Points
The file ties the standard library surface added for C23 to GCC's internal lock-free knowledge for atomic modes. It is both a conformance and ABI-consistency check. The opening source comment frames the testcase as: Test atomic_is_lock_free for char8_t..

## Risks
Lock-free classification is target-dependent, so backend mode-support changes can flip the outcome. A mismatch between the macro and the runtime predicate would indicate a front-end/header integration bug.

## Test/Build Signals
The primary harness mode is `dg-do run `.
