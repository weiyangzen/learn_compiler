# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-store-3.c
## Purpose
- Validates 4-byte atomic store behavior for direct and generic APIs.

## Important APIs/Data Structures
- Uses `int` globals `v` and `count`.
- Calls `__atomic_store_n` and `__atomic_store`.

## Control Flow
- Performs three direct stores and three generic stores, checking that `v` matches the expected incrementing state after each call.

## Dependencies
- Depends on 4-byte store support inline or through libatomic.

## Integration Points
- Exercises the common 4-byte exact store backend plus the generic wrapper path.

## Risks
- Memory-order differences are not observable in this single-threaded setup.

## Test/Build Signals
- Passing indicates correct 4-byte store semantics and symbol wiring.
