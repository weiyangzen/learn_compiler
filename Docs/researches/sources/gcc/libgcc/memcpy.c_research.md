# Research: sources/gcc/libgcc/memcpy.c

## Purpose
Provides a minimal fallback `memcpy` for environments where `libgcc` cannot assume the system libc implementation is present.

## Important APIs/data structures
- Single function: `void *memcpy(void *dest, const void *src, size_t len)`.
- Uses plain `char *` and `const char *` iterators.

## Control flow
Copies bytes from `src` to `dest` in forward order until `len` reaches zero, then returns the original destination pointer.

## Dependencies
- Only `<stddef.h>`.

## Integration points
- Drop-in replacement for the standard `memcpy` symbol when libc is unavailable or intentionally avoided.

## Risks
- No optimization for alignment or word-size copying.
- Like standard `memcpy`, overlapping ranges are not handled safely; callers needing overlap safety must use `memmove`.

## Test/build signals
- Build signal is simple freestanding compilation.
- Runtime signal is correct byte-for-byte copying on non-overlapping regions.
