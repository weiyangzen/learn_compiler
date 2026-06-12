# Research: sources/gcc/gcc/config/rs6000/mm_malloc.h

## Purpose
This runtime header provides `_mm_malloc` and `_mm_free` for PowerPC rs6000 intrinsics compatibility. It is part of the x86-intrinsics portability surface shipped by GCC for Power targets.

## Important APIs/data structures
- Exposes `void *_mm_malloc(size_t size, size_t alignment)`.
- Exposes `void _mm_free(void *ptr)`.
- Declares `posix_memalign` manually because `<stdlib.h>` may not expose it under the active feature macros.

## Control flow
`_mm_malloc` computes two alignment thresholds:
- `__vec_align = sizeof(__vector float)` to honor PowerPC vector alignment.
- `__malloc_align = 2 * sizeof(void *)` to recognize the minimum guaranteed GLIBC malloc alignment.
If the requested alignment matches both thresholds, it returns plain `malloc(size)`. Otherwise it bumps small alignments up to vector alignment and falls back to `posix_memalign`, returning `NULL` on failure. `_mm_free` always delegates to `free`.

## Dependencies
- Includes `<stdlib.h>`.
- Uses PowerPC vector type support (`__vector float`), `malloc`, `free`, and `posix_memalign`.
- Assumes ABI facts noted in comments: ELFv2 quadword alignment and glibc malloc alignment.

## Integration points
- Included by intrinsic compatibility headers and user code expecting Intel-style `_mm_malloc`.
- Supports aligned allocations for vectorized code on PowerPC, especially when porting x86 SIMD code.

## Risks
- The fast path assumes malloc alignment properties specific to Linux glibc; other libc environments may differ.
- Alignment is silently raised to vector alignment, which is correct for Power vectors but may surprise callers expecting a smaller exact alignment.
- Manual `posix_memalign` declaration can become mismatched if the platform signature changes.

## Test/build signals
- Compile-time signal is whether vector types and `size_t` are available.
- Runtime tests should cover exact-match fast path, alignment-upgrade behavior, and `NULL` returns on allocation failure.
- ABI-sensitive tests on ppc64 ELFv2 are useful because the comment explicitly cites its alignment requirements.
