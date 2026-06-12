# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/stdatomic-op-5.c

## Purpose
This runtime-plus-dump testcase checks that language-style operations on `atomic_int` are lowered to fetch/update primitives where possible rather than to compare-exchange loops. It also validates the resulting arithmetic at runtime.

## Important APIs/Data Structures
- `Atomic integer compound assignments, pre/post inc/dec, and pointer-based updates through `atomic_int *p`.`
- ``ATOMIC_VAR_INIT` initializers plus a `dg-final` tree-dump scan that rejects `__atomic_compare_exchange`.`
- `Helpers `test_inc_dec`, `test_add_sub`, `test_and`, `test_xor`, `test_or`, and `test_ptr`.`

## Control Flow
The helper functions apply all of the common compound-assignment and increment/decrement forms to `atomic_int` objects and verify the intermediate results. After compilation, the original tree dump is scanned to ensure `__atomic_compare_exchange` did not appear in the lowered representation.

## Dependencies
Headers/modules used directly: `<stdatomic.h>` Important harness options: `dg-options "-std=c11 -pedantic-errors -fdump-tree-original" `.

## Integration Points
The file sits at the intersection of standard atomic syntax, GCC's lowering choices, and tree-dump inspection. It is more implementation-specific than the width-specific fetch-op tests. The opening source comment frames the testcase as: Test we're able use __atomic_fetch_* where possible and verify we generate correct code..

## Risks
The runtime checks are stable, but the dump scan is intentionally tied to one lowering strategy. Backend or gimplification changes can require updating the scan expectation even when semantics stay correct.

## Test/Build Signals
The primary harness mode is `dg-do run `. It also uses 1 `dg-final` scan(s) to check GIMPLE, tree-dump, or assembler output. The test has conditional expected-failure or skip logic for known target limitations, which is part of its stability contract.
