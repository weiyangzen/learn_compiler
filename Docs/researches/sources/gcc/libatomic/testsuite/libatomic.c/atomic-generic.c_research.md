# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-generic.c
## Purpose
- Validates the generic object-based atomic builtins on a non-scalar aggregate type, ensuring they route to callable runtime implementations correctly.

## Important APIs/Data Structures
- Defines `test_struct` with `int array[10]` and uses global instances `zero`, `ones`, `a`, `b`, and local `c`.
- Calls generic `__atomic_store`, `__atomic_exchange`, `__atomic_load`, and `__atomic_compare_exchange`.

## Control Flow
- Stores a zeroed struct, exchanges in an all-ones struct while checking the old contents, then loads back and verifies bytewise equality with `memcmp`.
- Performs one successful generic compare-exchange back to zero and one failing compare-exchange that must refresh the expected buffer.

## Dependencies
- Depends on the generic runtime entry points from `gstore.c`, `gexch.c`, `gload.c`, and `gcas.c`, plus `memcmp`.

## Integration Points
- Exercises libatomic's arbitrary-size object machinery rather than the scalar exact-width builtins.
- Particularly relevant for struct-sized operations that exceed the exact scalar widths.

## Risks
- Uses a single aggregate size, so it does not cover misalignment or the full odd-size matrix that `generic-2.c` explores.

## Test/Build Signals
- Passing shows the generic builtins link and behave correctly for a 40-byte struct object.
