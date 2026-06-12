# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/c11-atomic-exec-7.c

## Purpose
This mixed runtime and dump-inspection test checks that atomic pointer `+=` and `-=` can use `__atomic_fetch_*` style lowering rather than falling back to a compare-exchange loop, even when pointee scaling is large. It simultaneously validates the runtime result of the pointer arithmetic.

## Important APIs/Data Structures
- ``TEST_TYPE` instantiates pointer arithmetic tests using very large pointee sizes.`
- `_Atomic pointers to `struct S [2]` where `struct S` size is driven by `UCHAR_MAX` or `USHRT_MAX`.`
- `A `dg-final` tree-dump scan rejects `__atomic_compare_exchange` in the lowered output.`

## Control Flow
`main` instantiates the macro for two signed integer types, moves the atomic pointer forward and back, and aborts on a wrong address. After compilation, the original tree dump is scanned to ensure no `__atomic_compare_exchange` call was needed.

## Dependencies
Headers/modules used directly: `<stdatomic.h>`, `<limits.h>` Important harness options: `dg-options "-std=c11 -pedantic-errors -fdump-tree-original" `.

## Integration Points
The file links front-end pointer arithmetic lowering with middle-end pattern selection for atomic updates. Its tree-dump oracle makes it more of an implementation test than a pure semantic test. The opening source comment frames the testcase as: Test we're able use __atomic_fetch_* where possible and verify we generate correct code..

## Risks
Any legitimate change in lowering strategy could require updating the scan. Large scaled offsets also make this a useful canary for overflow or multiplication bugs in atomic pointer updates.

## Test/Build Signals
The primary harness mode is `dg-do run `. It also uses 1 `dg-final` scan(s) to check GIMPLE, tree-dump, or assembler output. The test has conditional expected-failure or skip logic for known target limitations, which is part of its stability contract.
