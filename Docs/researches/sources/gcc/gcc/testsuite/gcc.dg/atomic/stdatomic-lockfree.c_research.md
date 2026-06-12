# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/stdatomic-lockfree.c

## Purpose
This runtime conformance test verifies that GCC's standard lock-free macros agree with runtime lock-free queries across the usual standard atomic types. It does not require every type to be lock-free; it requires internal consistency.

## Important APIs/Data Structures
- `Lock-free macros such as `ATOMIC_BOOL_LOCK_FREE`, `ATOMIC_CHAR16_T_LOCK_FREE`, and `ATOMIC_POINTER_LOCK_FREE`.`
- `Paired `_Atomic T` and typedef-based `atomic_T` objects for bool, character, integer, and pointer categories.`
- `Macro `CHECK_TYPE` cross-checks compile-time macros against `atomic_is_lock_free`.`

## Control Flow
`main` calls `CHECK_TYPE` for each supported category. The macro normalizes the allowed macro values, checks runtime results are boolean, and asserts that `0` or `2` macro promises are honored by `atomic_is_lock_free`.

## Dependencies
Headers/modules used directly: `<stdatomic.h>`, `<stdint.h>` Important harness options: `dg-options "-std=c11 -pedantic-errors" `.

## Integration Points
The file validates the contract between `<stdatomic.h>` macro definitions and the compiler/runtime's actual lock-free knowledge for each machine mode. The opening source comment frames the testcase as: Test atomic_is_lock_free..

## Risks
A mismatch here indicates a real integration bug between target capability tables, headers, and runtime predicates. The exact outcomes vary by target, but the consistency rule must hold everywhere.

## Test/Build Signals
The primary harness mode is `dg-do run `.
