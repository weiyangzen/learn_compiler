# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-store-2.c
## Purpose
- Checks 2-byte direct and generic atomic store behavior.

## Important APIs/Data Structures
- Uses `short` globals `v` and `count`.
- Calls `__atomic_store_n` and `__atomic_store`.

## Control Flow
- Writes incrementing values under relaxed, release, and seq-cst orders, verifying the stored result each time, then repeats the same pattern through the generic API.

## Dependencies
- Depends on 2-byte store support and the DejaGnu run harness.

## Integration Points
- Covers 2-byte store paths in both the sized and generic runtime layers.

## Risks
- Does not expose whether the implementation used exact hardware stores, word-CAS, or locks.

## Test/Build Signals
- Passing confirms correct 2-byte store semantics.
