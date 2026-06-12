# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-compare-exchange-2.c
## Purpose
- Checks 2-byte compare-exchange semantics for both the `_n` builtin and the generic by-address API across multiple memory orders.

## Important APIs/Data Structures
- Uses global `short` values `v`, `expected`, `max`, `desired`, and `zero`.
- Calls `__atomic_compare_exchange_n`, `__atomic_compare_exchange`, and `abort()`.

## Control Flow
- Runs the same success/failure sequence as the 1-byte variant: relaxed success, acquire failure updating `expected`, release success restoring zero, weak failure, and seq-cst success.
- Repeats the same assertions against the generic compare-exchange interface after resetting `v`.

## Dependencies
- Depends on 2-byte atomic support through inline code or libatomic fallback, plus the testsuite harness.

## Integration Points
- Targets the 2-byte exact-size runtime path and the generic dispatch path that should choose the same width-specific backend where possible.

## Risks
- Still single-threaded, so it does not expose race-window or ordering bugs that require concurrent observation.
- If the target emulates 2-byte atomics with larger-word CAS, this test only observes the visible contract, not adjacent-byte preservation directly.

## Test/Build Signals
- Successful execution confirms the compare-exchange ABI for 2-byte objects and correct expected-value writeback on failure.
