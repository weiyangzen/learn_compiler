# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-compare-exchange-3.c
## Purpose
- Validates 4-byte compare-exchange behavior for both direct and generic atomic APIs.

## Important APIs/Data Structures
- Uses `int` globals `v`, `expected`, `max`, `desired`, and `zero`.
- Calls `__atomic_compare_exchange_n` and `__atomic_compare_exchange`.

## Control Flow
- Performs the same staged contract checks as the smaller-width variants, covering success and failure paths with relaxed, acquire, release, acq_rel, and seq-cst orderings.
- Repeats all assertions through the generic entry point after resetting the storage.

## Dependencies
- Depends on the compiler/libatomic support for 4-byte compare-exchange and the DejaGnu run harness.

## Integration Points
- Hits one of the most common exact-width atomic paths, so failures here often indicate core backend issues rather than edge-case size handling.

## Risks
- Does not test alignment edge cases or generic odd-size fallback logic.
- Weak compare-exchange coverage remains minimal.

## Test/Build Signals
- Passing demonstrates correct 4-byte compare-exchange semantics for both exported interfaces.
