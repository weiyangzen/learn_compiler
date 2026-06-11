# Research: sources/binutils-gdb/libbacktrace/mmap.c

Source group: `group-000511-65c1c80f9515`
Grouped report: `Docs/researches/groups/group-000511-65c1c80f9515_research.md`

## `sources/binutils-gdb/libbacktrace/mmap.c`
- Purpose: async-signal-friendly allocator for libbacktrace using anonymous `mmap`, plus growable-vector helpers built on that allocator.
- Important symbols: `backtrace_alloc`, `backtrace_free`, `backtrace_vector_grow`, `backtrace_vector_finish`, `backtrace_vector_release`, and internal freelist node `backtrace_freelist_struct`.
- Key behavior: tries a lock-protected freelist first; falls back to page-sized `mmap`; rounds allocations to 8-byte alignment; large page-aligned frees may go to `munmap`, otherwise memory is recycled or intentionally leaked.
- Dependencies: `getpagesize`, `mmap`, `munmap`, GCC `__sync_*` atomics, `backtrace_state` fields such as `threaded`, `lock_alloc`, and `freelist`.
- Integration role: foundational allocator for state creation, debug-info loading, symbol tables, and vector-style builders elsewhere in libbacktrace.
- Risks: assumes 8-byte alignment is sufficient; freelist is capped at 16 entries and may leak by design; lock acquisition failure in threaded mode also leaks; `backtrace_vector_grow` frees old storage using `vec->size + vec->alc`, so callers must preserve those invariants carefully.
- Study notes: this file is central to libbacktrace’s “avoid malloc in signal context” design.
