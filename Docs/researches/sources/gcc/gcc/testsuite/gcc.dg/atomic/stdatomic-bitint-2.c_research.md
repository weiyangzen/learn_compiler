# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/stdatomic-bitint-2.c

## Purpose
This runtime C23 regression test extends the standard atomic API to `_BitInt(575)` values. It checks that the full family of standard atomic operations works correctly on wide bit-precise integers when the implementation supports that width.

## Important APIs/Data Structures
- `_Atomic `_BitInt(575)` object `v` plus helper scalars `count`, `res`, and `init`.`
- `Standard operations: `atomic_init`, `atomic_load/store`, `atomic_exchange`, `atomic_compare_exchange_*`, and `atomic_fetch_add/sub/and/xor/or`.`
- `A compile-time gate `#if __BITINT_MAXWIDTH__ >= ...` ensures the target width exists.`

## Control Flow
The file uses large literal constants to drive each atomic operation through multiple memory orders, validating returned old values, final stored values, exchange semantics, and compare-exchange behavior. `main` only executes the helpers when `__BITINT_MAXWIDTH__` is large enough, so unsupported targets do not falsely fail.

## Dependencies
Headers/modules used directly: `<stdatomic.h>` Important harness options: `dg-options "-std=c23 -pedantic-errors" `.

## Integration Points
It links GCC's newer `_BitInt` type system with its existing atomic lowering machinery and standard header interfaces. This is a useful cross-feature compatibility test. The opening source comment frames the testcase as: PR c/102989.

## Risks
Wide `_BitInt` atomics stress unusual mode sizes and constant handling. Support gaps can appear either in front-end typing or in backend/libatomic lowering for nonstandard widths.

## Test/Build Signals
The primary harness mode is `dg-do run { target bitint `.
