# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-store-4.c
## Purpose
- Verifies 8-byte store semantics for both direct and generic atomic store APIs.

## Important APIs/Data Structures
- Uses `long long` globals `v` and `count`.
- Includes `dg-options ""` and calls both store builtins.

## Control Flow
- Applies relaxed, release, and seq-cst stores with incrementing values, first through the typed builtin and then through the generic by-address builtin, checking the final stored value after each step.

## Dependencies
- Depends on functioning 8-byte store support.

## Integration Points
- Covers the 8-byte sized store implementation and generic dispatch.

## Risks
- As with other store tests, it validates value replacement but not cross-thread ordering.

## Test/Build Signals
- Passing confirms correct 8-byte store behavior.
