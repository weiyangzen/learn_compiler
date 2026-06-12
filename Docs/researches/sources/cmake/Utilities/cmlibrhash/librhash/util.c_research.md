# Research: sources/cmake/Utilities/cmlibrhash/librhash/util.c

## Purpose
`util.c` provides the fallback implementations behind LibRHash's aligned-allocation abstraction.

## Important APIs/Data Structures
- When `HAS_POSIX_ALIGNED_ALLOC` is defined, it exports `rhash_px_aalloc()` as a `posix_memalign()` wrapper.
- When `HAS_GENERIC_ALIGNED_ALLOC` is defined, it exports `rhash_aligned_alloc()` and `rhash_aligned_free()` using `malloc()` plus manual pointer adjustment and back-pointer storage.
- There are no complex structs; the generic path stores the original allocation immediately before the aligned pointer.

## Control Flow
- The active implementation is selected entirely at compile time.
- The POSIX path calls `posix_memalign()`, mirrors its error into `errno`, and returns the aligned pointer or `NULL`.
- The generic path over-allocates, rounds up to the requested alignment, stores the raw `malloc()` pointer in the preceding slot, and frees through that back-pointer.

## Dependencies
- Includes `util.h`.
- Uses `<errno.h>` in the POSIX path and `<assert.h>`/`<stdlib.h>` in the generic path.

## Integration Points
- `rhash.c` uses these helpers to allocate aligned aggregate hash contexts and aligned file I/O buffers.
- The chosen allocation strategy must stay consistent with the macros and prototypes in `util.h`.

## Risks
- The generic allocator assumes power-of-two alignment and enough headroom for a stored pointer; the assertions catch this only in debug-friendly builds.
- The POSIX wrapper assigns `errno` directly from `posix_memalign()`'s return value, which is intentional but means callers depend on that convention.

## Test/Build Signals
- Behavior varies by compile-time capability macros, so configuration coverage matters more than pure unit tests.
- Allocation/free round-trips with nontrivial alignments such as `64` are the key runtime signal.
