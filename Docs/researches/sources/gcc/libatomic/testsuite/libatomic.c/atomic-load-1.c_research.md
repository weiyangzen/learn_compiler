# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-load-1.c
## Purpose
- Verifies 1-byte atomic loads through both the `_n` builtin and generic by-address load API.

## Important APIs/Data Structures
- Uses global `char` variables `v` and `count`.
- Calls `__atomic_load_n`, `__atomic_load`, and `abort()`.

## Control Flow
- Reads `v` under relaxed, acquire, consume, and seq-cst orders, checking each returned value against an incrementing counter and then manually incrementing `v`.
- Repeats equivalent checks with the generic load API, which stores the result into `count`.

## Dependencies
- Depends on byte-load support through inline atomics or libatomic runtime paths.

## Integration Points
- Exercises both `load_n.c` and `gload.c` for the smallest scalar size.

## Risks
- Single-threaded checks confirm API semantics but not the architectural distinction between consume and acquire.

## Test/Build Signals
- Passing confirms byte-load symbols exist and return the expected visible values for both direct and generic interfaces.
