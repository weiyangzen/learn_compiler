# Research: sources/gcc/gcc/config/i386/pmm_malloc.h

## Purpose
This header provides aligned allocation helpers used by x86 intrinsic code: `_mm_malloc` and `_mm_free`. It bridges GCC intrinsic users to `malloc`, `free`, and `posix_memalign` without requiring full visibility from the standard headers.

## Important APIs/Data Structures
The two exported APIs are `_mm_malloc(size_t size, size_t alignment)` and `_mm_free(void *ptr)`. The allocation helper normalizes small alignments before calling `posix_memalign`, with special handling for `alignment == 1`, `alignment == 2`, and 64-bit pointer-size cases where alignment `4` is raised to `sizeof(void *)`.

## Control Flow
The file includes `<stdlib.h>`, declares `posix_memalign` itself if needed, and then uses small runtime branches inside `_mm_malloc` to choose `malloc`, normalize alignment, or fall back to `NULL` on allocation failure. `_mm_free` is a direct wrapper over `free`.

## Dependencies
It depends on the C library allocation APIs and on `size_t`. The manual declaration of `posix_memalign` is intentionally independent of whether `<stdlib.h>` exposed the prototype.

## Integration Points
This header is widely used alongside SIMD intrinsic code that wants a consistent aligned-allocation helper. It is a library-support utility rather than a CPU-instruction wrapper.

## Risks
Manual declaration of `posix_memalign` is portable in intent but can still be sensitive to libc signature changes or C++ exception specifications. The alignment normalization rules are also behavioral policy, so changing them can break existing assumptions.

## Test/Build Signals
Useful signals are compile tests in both C and C++ modes and runtime tests that confirm returned pointer alignment, handling of small alignments, and `NULL` on failure. This file is one of the few in the set with meaningful host-runtime behavior independent of CPU features.
