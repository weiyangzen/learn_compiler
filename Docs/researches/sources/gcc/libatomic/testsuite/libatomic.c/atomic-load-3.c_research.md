# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-load-3.c
## Purpose
- Checks 4-byte atomic load behavior across direct and generic APIs and multiple memory orders.

## Important APIs/Data Structures
- Uses `int` globals `v` and `count`.
- Calls `__atomic_load_n` and `__atomic_load`.

## Control Flow
- Performs sequential load-and-verify steps for relaxed, acquire, consume, and seq-cst orders, then repeats them with the generic API.

## Dependencies
- Depends on 4-byte load support inline or through libatomic.

## Integration Points
- Exercises a central exact-width load path and the generic wrapper that should reuse it for aligned 4-byte objects.

## Risks
- Consume-order distinctions are not meaningfully stressed in a single-threaded test.

## Test/Build Signals
- Passing indicates correct 4-byte load semantics and symbol availability.
