# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-store-1.c
## Purpose
- Verifies byte-sized atomic store behavior for both direct `_n` and generic store APIs.

## Important APIs/Data Structures
- Uses `char` globals `v` and `count`.
- Calls `__atomic_store_n` and generic `__atomic_store`.

## Control Flow
- Stores incrementing values under relaxed, release, and seq-cst orders and checks that `v` reflects the expected new value after each store.
- Repeats the same observable contract using the generic by-address store API.

## Dependencies
- Depends on byte-store support inline or via libatomic.

## Integration Points
- Exercises both `store_n.c` and `gstore.c` for 1-byte values.

## Risks
- No concurrent observer exists, so release/seq-cst differences are not behaviorally distinguished here.

## Test/Build Signals
- Passing confirms byte-store symbol availability and basic store semantics for both APIs.
