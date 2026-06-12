# Research: sources/cmake/Utilities/cmlibrhash/librhash/util.h

## Purpose
`util.h` defines low-level utility macros for atomic compare-and-swap, alignment calculations, and the platform-selected aligned allocation API used by LibRHash.

## Important APIs/Data Structures
- `RHASH_ASSERT()` is a compile-time assertion macro.
- `atomic_compare_and_swap()` is mapped to GCC/ICC builtins, Windows `InterlockedCompareExchange`, Solaris `atomic_cas_32`, or a naive fallback.
- Alignment helpers include `DEFAULT_ALIGNMENT`, `ALIGN_SIZE_BY()`, `IS_SIZE_ALIGNED_BY()`, and `IS_PTR_ALIGNED_BY()`.
- The header chooses one aligned-allocation backend and exposes `rhash_aligned_alloc()`/`rhash_aligned_free()`, with `rhash_px_aalloc()` as the POSIX helper prototype.

## Control Flow
- There is no runtime logic in the header, but compile-time feature detection drives which atomic and allocation APIs the rest of LibRHash sees.
- The fallback atomic macro is not truly atomic and exists only when no better builtin is available.

## Dependencies
- Includes `<stdlib.h>` and, in some branches, `<windows.h>`, `<atomic.h>`, or `ustd.h`.
- Depends on compiler and libc feature macros such as `__GNUC__`, `_MSC_VER`, `_POSIX_VERSION`, and `__GLIBC__`.

## Integration Points
- `rhash.c` uses `DEFAULT_ALIGNMENT`, pointer-alignment checks, aligned allocation, and atomic state transitions from this header.
- The hash implementations use alignment-test macros for their no-copy fast paths.

## Risks
- The prototype for `rhash_px_aalloc()` is declared as `(size_t size, size_t alignment)` while the implementation uses `(size_t alignment, size_t size)`; the macro call site matches the semantic order, so this declaration mismatch is a maintenance hazard even if current compilation tolerates it.
- The fallback atomic path is not safe for real multithreaded use, so cancellation semantics degrade on unsupported toolchains.
- Feature-detection logic is dense and platform-sensitive, making configuration bugs plausible.

## Test/Build Signals
- This file needs build-matrix coverage across Windows, modern C11 libc, POSIX `posix_memalign()`, and generic fallback environments.
- Runtime validation should at least confirm alignment guarantees and safe freeing for `DEFAULT_ALIGNMENT` allocations.
