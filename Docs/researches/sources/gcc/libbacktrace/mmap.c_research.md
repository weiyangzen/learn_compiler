# Research: sources/gcc/libbacktrace/mmap.c

## Purpose
Implements libbacktrace's internal allocator on platforms with anonymous `mmap`. The design favors async-signal-safe allocation patterns over general-purpose `malloc`, which matters because backtrace collection can run from crash paths and signal handlers.

## Important APIs and Data Structures
- `backtrace_alloc` allocates from a freelist when possible and falls back to page-sized `mmap`.
- `backtrace_free` returns blocks to the freelist or `munmap`s large page-aligned regions.
- `backtrace_vector_grow`, `backtrace_vector_finish`, and `backtrace_vector_release` provide append-only storage used by parsers elsewhere in libbacktrace.
- `struct backtrace_freelist_struct` tracks recyclable blocks.
- The implementation mutates `struct backtrace_state` fields such as `freelist`, `threaded`, and `lock_alloc`.

## Control Flow
Allocation first tries to take the allocator lock when threading is enabled. If the lock is held, the code skips freelist reuse and directly maps fresh pages, preferring progress over contention. Freelist reuse can split larger blocks and recursively return the remainder. Vector growth computes a larger capacity, allocates a replacement region, copies old bytes, and frees the previous tail allocation. Release paths preserve 8-byte alignment before returning spare capacity.

## Dependencies
Depends on POSIX VM APIs from `<sys/mman.h>` and page size from `getpagesize`. It also relies on `internal.h` definitions for `backtrace_state`, `backtrace_vector`, atomic lock builtins, and callback typedefs.

## Integration Points
This allocator underpins file readers, DWARF loaders, symbol-table builders, and decompression helpers across libbacktrace. The vector helpers are the common storage primitive used by format-specific loaders such as XCOFF and COFF code.

## Risks
Small blocks are intentionally leaked when freelist management would be expensive, so repeated unusual allocation patterns can grow RSS. The alignment assumption is fixed at 8 bytes, which is pragmatic but architecture-sensitive. Lock elision under contention trades reuse for safety, so memory usage can spike in heavily threaded symbolization scenarios.

## Test/Build Signals
`unittest.c` directly exercises `backtrace_vector_release`, and many higher-level tests depend on this allocator transitively. Build selection is platform-driven: this file is meaningful only when anonymous `mmap` support exists.
