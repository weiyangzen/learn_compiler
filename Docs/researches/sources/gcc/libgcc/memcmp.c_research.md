# Research: sources/gcc/libgcc/memcmp.c

## Purpose
Supplies a tiny fallback `memcmp` implementation for configurations that need a libc replacement inside or alongside `libgcc`.

## Important APIs/data structures
- Single exported function: `int memcmp(const void *str1, const void *str2, size_t count)`.
- Uses byte pointers `const unsigned char *s1` and `*s2`.

## Control flow
Walks both buffers byte by byte until `count` reaches zero or a mismatch is found. On mismatch it returns `-1` or `1` based on the ordering of the differing bytes; otherwise it returns `0`.

## Dependencies
- Only `<stddef.h>`.

## Integration points
- Can be linked when the surrounding runtime cannot rely on a full libc implementation.
- Semantically mirrors the standard C library API.

## Risks
- Byte-at-a-time implementation is simple but not optimized.
- Assumes the usual `memcmp` tri-state semantics are sufficient for callers.

## Test/build signals
- Build signal is trivial standalone compilation.
- Runtime signal is conformance to standard `memcmp` behavior on equal, less-than, and greater-than byte sequences.
