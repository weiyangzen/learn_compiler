# Research: sources/gcc/libbacktrace/read.c

## Purpose
Implements the non-`mmap` fallback for file views by copying bytes into libbacktrace-managed memory.

## Important APIs and Data Structures
- `backtrace_get_view` seeks and reads an exact slice into memory obtained from `backtrace_alloc`.
- `backtrace_release_view` returns that memory via `backtrace_free`.
- `struct backtrace_view` again carries `data`, `base`, and `len`.

## Control Flow
The getter validates the requested size, seeks to the file offset, allocates a buffer, and loops until the requested number of bytes has been read or EOF/error occurs. Short reads and I/O failures trigger error callbacks and cleanup. The releaser clears the view after returning storage.

## Dependencies
Uses `lseek`/`read` from POSIX, plus the custom allocator from `mmap.c` or an equivalent platform allocator implementation selected elsewhere.

## Integration Points
This file shares the same API as `mmapio.c`, so object-format readers remain agnostic to how file bytes arrive. It is the portability path for systems where mapped I/O is unavailable or undesirable.

## Risks
The repeated `read` call currently targets `view->base` rather than an incremented pointer, so correctness depends on the first read satisfying the entire request; otherwise subsequent chunks overwrite the buffer prefix. That is a real behavioral risk for large or interrupted reads. The error cleanup also assumes the allocator is compatible with direct `free`-style semantics.

## Test/Build Signals
No dedicated unit test is listed, but all format readers rely on correct view population. Builds that disable `mmap` support implicitly route object parsing through this implementation.
