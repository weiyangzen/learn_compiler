# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-compare-exchange-1.c
## Purpose
- Verifies byte-sized `__atomic_compare_exchange_n` and generic `__atomic_compare_exchange` behavior across strong/weak modes and valid memory-order combinations.

## Important APIs/Data Structures
- Global `char` variables `v`, `expected`, `max`, `desired`, and `zero`.
- Uses `__atomic_compare_exchange_n`, generic `__atomic_compare_exchange`, `STRONG`, `WEAK`, and `abort()`.

## Control Flow
- Starts from zeroed state, checks a successful strong compare-exchange, then a failing acquire attempt that must update `expected`, then another successful release-style replacement.
- Repeats the pattern with a weak failure and a final seq-cst success.
- Resets `v` and repeats the same verification with the generic by-address compare-exchange API.

## Dependencies
- Depends on compiler builtins lowering to libatomic or inline support, plus the DejaGnu `dg-do run` harness.

## Integration Points
- Exercises both the sized compare-exchange implementation path and the generic wrapper path for 1-byte objects.
- A failure can indicate issues in `gcas.c`, the sized compare-exchange implementation, or memory-order plumbing.

## Risks
- This is a single-threaded semantic test; it validates return values and expected-value updates, not actual inter-thread ordering.
- Weak compare-exchange is only tested on a case where failure is acceptable, so spurious-success behavior is not stressed.

## Test/Build Signals
- The `dg-do run` marker means it must execute successfully on the target.
- Passing shows 1-byte compare-exchange symbols exist and obey basic success/failure contracts for both exact and generic forms.
