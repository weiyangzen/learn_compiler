# Research: sources/gcc/libbacktrace/alloc.c

## Purpose
`alloc.c` provides the non-`mmap` allocator backend for `libbacktrace`. It is the fallback implementation for platforms without anonymous `mmap`, trading signal-safety for portability by using `malloc`, `realloc`, and `free`.

## Important APIs/Data Structures
- Exported allocator hooks:
  - `backtrace_alloc`
  - `backtrace_free`
  - `backtrace_vector_grow`
  - `backtrace_vector_finish`
  - `backtrace_vector_release`
- Uses opaque `struct backtrace_state *` for API compatibility, though this backend does not consult state.
- Operates on `struct backtrace_vector`, using `base`, `size`, and `alc` to track allocated storage and remaining capacity.
- Error propagation uses `backtrace_error_callback`.

## Control Flow
- `backtrace_alloc` directly calls `malloc(size)` and reports `"malloc"` plus `errno` if allocation fails and an error callback is present.
- `backtrace_free` simply frees the passed pointer.
- `backtrace_vector_grow` checks remaining capacity, computes a new allocation size with a growth heuristic, `realloc`s the vector storage, then returns the next writable slice and updates bookkeeping.
- `backtrace_vector_finish` cannot cheaply preserve spare capacity because growth already used `realloc`, so it delegates to `backtrace_vector_release`, returns the final base pointer, and resets the vector structure.
- `backtrace_vector_release` shrinks the buffer to exact size, or frees it entirely when `size == 0`.

## Dependencies
- Includes generated `config.h`, standard allocation headers, `backtrace.h`, and internal definitions from `internal.h`.
- Depends on the internal definition of `struct backtrace_vector` and the external error-callback contract declared in `backtrace.h`.

## Integration Points
- Serves as one of the selectable allocator backends referenced from `Makefile.in` through `ALLOC_FILES`.
- Supports higher-level routines such as `backtrace_full` indirectly through the shared allocator API declared in internal headers.
- Pairs with `allocfail.c` conceptually: allocation-failure tests exercise code paths that rely on these hooks or on an instrumented variant of them.

## Risks
- The header comment explicitly notes that `malloc`-based allocation makes backtrace collection unsafe in signal handlers.
- Growth arithmetic depends on `vec->size + size` fitting in `size_t`; the code defends against undersized growth but not all possible overflow conditions.
- `backtrace_vector_grow` unconditionally calls `error_callback` on `realloc` failure, unlike `backtrace_alloc`, so callers must supply a non-NULL callback there.
- `backtrace_vector_finish` always releases spare capacity, which is simple but may increase realloc churn for repeated use.

## Test/Build Signals
- `Makefile.in` lists `alloc.c` in `ALLOC_FILES`, showing it is a build-selectable backend rather than dead support code.
- Native test builds include `libbacktrace_alloc.la`, `btest_alloc`, and `unittest_alloc`, which signal explicit coverage for the allocation-backed path.
- The implementation’s use of standard libc allocation calls means behavior will vary with allocator semantics and host `errno` behavior.
