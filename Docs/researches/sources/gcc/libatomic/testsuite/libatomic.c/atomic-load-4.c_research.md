# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-load-4.c
## Purpose
- Verifies 8-byte load behavior for the direct and generic atomic APIs.

## Important APIs/Data Structures
- Uses `long long` globals `v` and `count`.
- Includes `dg-options ""` and calls both load builtins.

## Control Flow
- Reads the incrementing value under relaxed, acquire, consume, and seq-cst orderings, then repeats the same checks with the generic load API.

## Dependencies
- Depends on 8-byte load support on the configured target.

## Integration Points
- Covers the 8-byte exact load implementation and the generic dispatcher.

## Risks
- As with other load tests, it does not exercise inter-thread visibility differences.

## Test/Build Signals
- Passing confirms correct observable 8-byte load behavior.
