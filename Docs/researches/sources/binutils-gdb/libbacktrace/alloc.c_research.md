# Research: sources/binutils-gdb/libbacktrace/alloc.c

Source group: `group-000508-9c2c02494b73`
Grouped report: `Docs/researches/groups/group-000508-9c2c02494b73_research.md`

## `sources/binutils-gdb/libbacktrace/alloc.c`
- Provides the malloc/realloc/free-based allocator backend used when anonymous `mmap` is unavailable; comments explicitly note this makes backtrace operations unsafe in signal handlers.
- Important symbols: `backtrace_alloc`, `backtrace_free`, `backtrace_vector_grow`, `backtrace_vector_finish`, `backtrace_vector_release`. These are internal allocation primitives used by higher-level parsing/state code through `internal.h`.
- `backtrace_vector_grow` uses a growth heuristic: `32 * size` for first allocation, then doubling until 4 KiB, then fixed 4 KiB increments. It tracks used bytes in `vec->size` and remaining slack in `vec->alc`.
- Error handling is callback-based. `backtrace_alloc` suppresses reporting if `error_callback == NULL`; `backtrace_vector_grow` and `backtrace_vector_release` always call the callback on `realloc` failure.
- Integration role: `Makefile.in` builds alternate libraries around this file, including `libbacktrace_alloc.la` and `instrumented_alloc.lo`-based test variants. That makes this allocator backend central both to fallback runtime behavior and allocation-failure testing.
- Risks/study notes: integer growth arithmetic relies on `size_t` and has no explicit overflow checks; correctness depends on `struct backtrace_vector` semantics from `internal.h`. `backtrace_vector_finish` first shrinks/releases then returns ownership of `vec->base`, so callers must understand that vector storage is detached, not copied.
