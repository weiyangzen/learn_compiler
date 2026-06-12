# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-load-2.c
## Purpose
- Validates 2-byte atomic load semantics for direct and generic load interfaces.

## Important APIs/Data Structures
- Uses `short` globals `v` and `count`.
- Calls `__atomic_load_n` and `__atomic_load`.

## Control Flow
- Checks sequentially observed values under relaxed, acquire, consume, and seq-cst orders, then repeats the same logic with the generic API.

## Dependencies
- Depends on 2-byte load support and the DejaGnu run harness.

## Integration Points
- Covers both the width-specific load path and the generic dispatcher for a common narrow scalar size.

## Risks
- Does not test alignment edge cases or concurrent behavior.

## Test/Build Signals
- Passing confirms correct observable load results for 2-byte objects.
