# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-117.c

## Purpose
Extends `bitint-115.c` to several legacy `__sync_*` builtins, confirming they reject `_BitInt(128)` pointers when no native `int128` support exists.

## Important APIs/Data Structures
`foo(_BitInt(128) *b)` calls `__sync_add_and_fetch`, `__sync_val_compare_and_swap`, `__sync_bool_compare_and_swap`, `__sync_lock_test_and_set`, and `__sync_lock_release`.

## Control Flow
Linear list of builtin invocations, each with a conditional expected incompatibility diagnostic.

## Dependencies
Requires `bitint575` and `-std=c23`; errors are expected only for `{ ! int128 }`.

## Integration Points
Exercises the full overload set for legacy atomic builtins on wide `_BitInt` operands.

## Risks
Inconsistent builtin gating would let some unsupported sync operations through and reject others. This file checks that the policy is uniform.

## Test/Build Signals
Compile-only signal with conditional errors.
