# Research: sources/binutils-gdb/libbacktrace/atomic.c

Source group: `group-000508-9c2c02494b73`
Grouped report: `Docs/researches/groups/group-000508-9c2c02494b73_research.md`

## `sources/binutils-gdb/libbacktrace/atomic.c`
- Compatibility implementation for atomic helpers when the compiler has legacy `__sync_*` builtins but not newer `__atomic_*` builtins.
- Entire file is conditionally compiled under `!HAVE_ATOMIC_FUNCTIONS && HAVE_SYNC_FUNCTIONS`; otherwise it contributes nothing. That makes it a portability shim, not always-active runtime logic.
- Important symbols: `backtrace_atomic_load_pointer`, `backtrace_atomic_load_int`, `backtrace_atomic_store_pointer`, `backtrace_atomic_store_size_t`, `backtrace_atomic_store_int`. Each is implemented as a compare-and-swap loop that retries until the value is stable or updated.
- Integration role: these helpers are part of threading support used internally by libbacktrace state caching. `backtrace.h` exposes the threaded/non-threaded state choice, and `backtrace-supported.h` exposes `BACKTRACE_SUPPORTS_THREADS`; this file is part of making threaded mode work on older compilers.
- Risks: `backtrace_atomic_store_int` uses a `size_t old` temporary for an `int *`, which works only if the builtin usage and conversions are accepted as intended on target compilers. The code assumes `__sync_bool_compare_and_swap` gives sufficient barrier semantics for libbacktrace’s internal publication patterns.
- Study note: since `internal.h` is not shown, exact memory-order expectations are not visible; this file should be read as “best available portability fallback,” not as a general-purpose atomics abstraction.
