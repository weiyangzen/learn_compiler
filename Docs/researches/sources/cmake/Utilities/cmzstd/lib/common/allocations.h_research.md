# Research: sources/cmake/Utilities/cmzstd/lib/common/allocations.h

## Purpose

`allocations.h` provides small inline helpers that normalize how Zstandard common code uses either user-supplied custom allocators or default dependency-backed allocation functions.

## Important APIs and Data Structures

The three helpers are `ZSTD_customMalloc(size_t, ZSTD_customMem)`, `ZSTD_customCalloc(size_t, ZSTD_customMem)`, and `ZSTD_customFree(void*, ZSTD_customMem)`. The key data structure is `ZSTD_customMem`, imported from `zstd.h`, which carries `customAlloc`, `customFree`, and `opaque` callback state.

## Control Flow

Each helper is a simple inline dispatch. `ZSTD_customMalloc()` uses `customAlloc` when present and otherwise falls back to `ZSTD_malloc`. `ZSTD_customCalloc()` either performs `customAlloc` followed by `ZSTD_memset(ptr, 0, size)` or falls back to `ZSTD_calloc(1, size)`. `ZSTD_customFree()` ignores null pointers, then prefers `customFree` when provided and otherwise calls `ZSTD_free`.

## Dependencies

The file includes `zstd_deps.h` for `ZSTD_malloc`/`ZSTD_calloc`/`ZSTD_free`/`ZSTD_memset`, `compiler.h` for `MEM_STATIC`, and `../zstd.h` for `ZSTD_customMem`. It is entirely header-only.

## Integration Points

These helpers are shared allocation glue for Zstandard contexts and workspaces that accept caller-defined memory hooks. They let higher layers avoid repeating the same "custom allocator or default allocator" branching in multiple translation units.

## Risks

`ZSTD_customCalloc()` assumes a custom allocator behaves like `malloc`, not true `calloc`, and it zeroes the returned memory unconditionally without checking for allocation failure before `ZSTD_memset(ptr, 0, size)`. That matches the surrounding code's expectations but means the caller-supplied allocator contract must be sane. Because the helpers are inline, misuse propagates everywhere they are included.

## Test/Build Signals

Signals include successful compilation in both C and C++ modes, correct use of default allocators when custom hooks are null, and targeted tests that inject custom allocation callbacks, especially for zero-initialization behavior and free-path symmetry.
