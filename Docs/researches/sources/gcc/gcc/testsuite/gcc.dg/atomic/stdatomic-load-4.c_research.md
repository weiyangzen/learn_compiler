# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/stdatomic-load-4.c

## Purpose
This runtime test validates standard atomic loads on `long long` values. It checks that each load returns the current stored value under every legal load memory order.

## Important APIs/Data Structures
- `_Atomic `long long` object `v` and non-atomic counter `count`.`
- ``atomic_load_explicit` with relaxed, acquire, consume, and seq_cst ordering.`
- `Default `atomic_load` for the final check.`

## Control Flow
`main` initializes the atomic object to zero, repeatedly loads it, compares the result to `count`, and increments the object between checks. The final plain `atomic_load` must observe the last incremented value.

## Dependencies
Headers/modules used directly: `<stdatomic.h>` Important harness options: `dg-options "-std=c11 -pedantic-errors" `.

## Integration Points
The file covers the basic `<stdatomic.h>` load API and its mapping to GCC's load-lowering path for each scalar width. The opening source comment frames the testcase as: Test atomic_load routines for existence and proper execution on 8-byte values with each valid memory model..

## Risks
The test is simple, so failures usually indicate a serious issue in load typing, permitted memory-order handling, or target-specific lowering for the width under test.

## Test/Build Signals
The primary harness mode is `dg-do run `.
