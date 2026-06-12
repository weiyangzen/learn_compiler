# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-exchange-3.c
## Purpose
- Confirms correct 4-byte exchange behavior for `_n` and generic atomic interfaces.

## Important APIs/Data Structures
- Uses `int` globals `v`, `count`, and `ret`.
- Calls `__atomic_exchange_n` and `__atomic_exchange`.

## Control Flow
- Applies exchanges with relaxed through seq-cst memory orders, checking old-value returns and updated storage each time.
- Then repeats the checks using the generic by-address exchange API.

## Dependencies
- Depends on 4-byte exchange support inline or through libatomic.

## Integration Points
- Exercises a central exact-width exchange path that many targets implement directly.

## Risks
- Does not cover overlapping `vptr`/`rptr` behavior, which is tested more directly in `generic-2.c`.

## Test/Build Signals
- Passing indicates correct 4-byte exchange contract handling.
