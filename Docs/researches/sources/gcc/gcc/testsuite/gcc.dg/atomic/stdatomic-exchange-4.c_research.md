# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/stdatomic-exchange-4.c

## Purpose
This runtime testcase checks standard atomic exchange on `long long` values. It verifies that each call returns the previous value while replacing the destination with the requested new value.

## Important APIs/Data Structures
- `_Atomic `long long` object `v` and scalar temporaries `count` and `ret`.`
- ``atomic_exchange_explicit` with all legal exchange memory orders.`
- `Default-order `atomic_exchange` as the final sanity check.`

## Control Flow
`main` monotonically increments `count`, performs exchanges under each explicit memory order, and checks the returned old value every time. It ends with the default `atomic_exchange` form and validates both the returned prior value and the final stored value.

## Dependencies
Headers/modules used directly: `<stdatomic.h>` Important harness options: `dg-options "-std=c11 -pedantic-errors" `.

## Integration Points
The file tests the `stdatomic.h` API layer and the underlying swap lowering used by GCC for exchange operations. The opening source comment frames the testcase as: Test atomic_exchange routines for existence and proper execution on 8-byte values with each valid memory model..

## Risks
Exchange is simpler than compare-exchange but still depends on correct mapping of memory orders and width-specific lowering. Any mismatch between returned old value and stored new value shows up immediately here.

## Test/Build Signals
The primary harness mode is `dg-do run `.
