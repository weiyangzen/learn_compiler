# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-compare-exchange-4.c
## Purpose
- Verifies 8-byte compare-exchange semantics for direct and generic atomic interfaces.

## Important APIs/Data Structures
- Uses `long long` globals for the tested value, expected value, desired value, and sentinels.
- Includes `dg-options ""`, which keeps the test neutral about extra compiler flags.

## Control Flow
- Mirrors the 1/2/4-byte compare-exchange test sequence across all major valid memory-order combinations and both strong and weak modes.
- Repeats the assertions with the generic API after resetting the storage.

## Dependencies
- Depends on 8-byte atomic support on the target, either natively or via libatomic runtime fallback.

## Integration Points
- Exercises the 8-byte path that often corresponds to machine-word or doubleword atomics on 64-bit targets.

## Risks
- On 32-bit targets, this may rely on heavier fallback code, but the test still only checks visible semantics, not implementation strategy.

## Test/Build Signals
- Passing indicates working 8-byte compare-exchange symbols and correct failure-side expected-value updates.
