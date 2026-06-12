# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/stdatomic-store-4.c

## Purpose
This runtime test validates standard atomic initialization and store operations on `long long` values. It checks that each store writes the intended value and that the API accepts the standard store memory orders.

## Important APIs/Data Structures
- `_Atomic `long long` object `v` with scalar `count`.`
- ``atomic_init`, `atomic_store_explicit`, and default `atomic_store`.`
- `Store orders `memory_order_relaxed`, `memory_order_release`, and `memory_order_seq_cst`.`

## Control Flow
`main` initializes `v` with `atomic_init`, then performs explicit stores while incrementing `count` and checking the written value after each call. A final default `atomic_store` verifies the non-explicit form.

## Dependencies
Headers/modules used directly: `<stdatomic.h>` Important harness options: `dg-options "-std=c11 -pedantic-errors" `.

## Integration Points
The file covers the `<stdatomic.h>` store surface and its mapping onto GCC's store-lowering path for fixed-width scalar types. The opening source comment frames the testcase as: Test atomic_store routines for existence and proper execution on 8-byte values with each valid memory model..

## Risks
Store tests are straightforward, so failures usually indicate a serious regression in allowed memory-order handling or width-specific lowering.

## Test/Build Signals
The primary harness mode is `dg-do run `.
