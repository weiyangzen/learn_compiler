# Research: sources/gcc/gcc/config/i386/gmm_malloc.h

## Purpose
This header provides the `_mm_malloc` and `_mm_free` convenience APIs for aligned heap allocation used by x86 intrinsic consumers. It offers a portable fallback implementation layered on `malloc`/`free`.

## Important APIs/data structures
- `_mm_malloc(size_t, size_t)`
- `_mm_free(void *)`
- Implicit metadata layout: the original `malloc` pointer is stored in the word immediately before the aligned user pointer.

## Control flow
1. Includes `stdlib.h` and, in hosted mode, `errno.h`.
2. `_mm_malloc` validates that alignment is a power of two; on failure it sets `errno = EINVAL` in hosted builds.
3. Zero-size requests return null.
4. Alignment is rounded up to at least `2 * sizeof(void *)` to ensure room for the back-pointer and a conservative minimum alignment.
5. The function over-allocates with `malloc`, rounds the returned address upward, stores the original allocation just before the aligned result, and returns the aligned pointer.
6. `_mm_free` checks for null and frees the stored original pointer.

## Dependencies
- Standard C allocation APIs only.
- Hosted-mode behavior depends on `errno` and `EINVAL`.

## Integration points
- Used by x86 intrinsic code that wants aligned dynamic storage without manually managing platform-specific allocation APIs.
- Public API compatibility matters because external code may pair `_mm_malloc` and `_mm_free` directly.

## Risks
- The header assumes `malloc` already returns at least pointer-sized alignment and that the one-word back-pointer scheme is safe.
- Callers must pair `_mm_malloc` with `_mm_free`; mixing with plain `free` is incorrect.
- Integer overflow on `__size + __align` is theoretically possible for extreme sizes.

## Test/build signals
- Basic build signal is successful inclusion.
- Useful runtime tests cover power-of-two validation, returned alignment, zero-size behavior, and correct deallocation round-tripping.
