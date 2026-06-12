# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-18.c

## Purpose
Checks that `_Atomic _BitInt` objects participate in compound assignment and the `__atomic_*` builtins, including very wide values and mixed memory orders.

## Important APIs/Data Structures
Global atomics `a` through `e`, plain unsigned `_BitInt(575) f`, helper functions `foo`, `bar`, `baz`, and `main` using `__atomic_fetch_add`, `__atomic_sub_fetch`, `__atomic_fetch_and`, `__atomic_xor_fetch`, `__atomic_fetch_or`, and `__atomic_nand_fetch`.

## Control Flow
`main` performs local atomic arithmetic, then chains several builtin calls whose results accumulate into `f`. The helpers vary whether the atomic object is passed directly or through a returned pointer.

## Dependencies
Requires `-std=c23 -pedantic-errors` and `_BitInt` support.

## Integration Points
Exercises atomic type formation, compound assignment on atomic `_BitInt`, builtin overload resolution, and lowering of large integer atomic operations.

## Risks
Wide atomics are a common backend stress point. Mis-sized modes or incomplete builtin support would surface here quickly.

## Test/Build Signals
Compile-only signal; the test is mainly checking acceptance and lowering of the atomic operations.
