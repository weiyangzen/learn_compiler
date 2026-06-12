# Research: sources/gcc/libgcc/memmove.c

## Purpose
Implements a compact fallback `memmove` that supports overlapping source and destination ranges.

## Important APIs/data structures
- Single function: `void *memmove(void *dest, const void *src, size_t len)`.
- Uses forward and backward byte pointers depending on address order.

## Control flow
If `dest < src`, it copies bytes forward. Otherwise it computes pointers to the last source and destination byte and copies backward so overlap does not corrupt unread input. It returns the original destination pointer.

## Dependencies
- Only `<stddef.h>`.

## Integration points
- Standard-library substitute in low-runtime or freestanding builds.
- More conservative than `memcpy` for callers with overlapping regions.

## Risks
- Unoptimized byte loop.
- Correctness depends on the simple address-order heuristic, which matches normal `memmove` semantics for flat memory.

## Test/build signals
- Build signal is trivial standalone compilation.
- Runtime signal is correct behavior for both overlapping and non-overlapping copies, especially `dest > src` overlap cases.
