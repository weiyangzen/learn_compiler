# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-exchange-1.c
## Purpose
- Checks byte-sized `__atomic_exchange_n` and generic `__atomic_exchange` semantics across the standard store-like memory orders.

## Important APIs/Data Structures
- Uses global `char` variables `v`, `count`, and `ret`.
- Calls `__atomic_exchange_n`, generic `__atomic_exchange`, and `abort()`.

## Control Flow
- Repeatedly exchanges incrementing values into `v`, asserting that the returned old value matches the previous counter for relaxed, acquire, release, acq_rel, and seq-cst orderings.
- Repeats the same observable contract with the generic API that writes the old value into `ret`.

## Dependencies
- Depends on the direct or libatomic-provided exchange implementation for 1-byte objects and the DejaGnu run harness.

## Integration Points
- Exercises both `exch_n.c` and `gexch.c` behavior for the smallest width.

## Risks
- This test is purely functional and does not detect whether the implementation used a lock, CAS loop, or direct hardware exchange.

## Test/Build Signals
- Passing confirms existence of byte exchange symbols and correct return-value/update behavior for both direct and generic APIs.
