# Research: sources/binutils-gdb/gnulib/import/malloc/scratch_buffer_dupfree.c

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/malloc/scratch_buffer_dupfree.c`
Implements `__libc_scratch_buffer_dupfree`. If the buffer still uses inline storage, it allocates a new heap copy and `memcpy`s; if already heap-backed, it `realloc`s down/up to the requested `size` and returns either the resized pointer or the original pointer on failure. Integration is ABI-oriented via `libc_hidden_def`; subtle point: the heap-backed failure path preserves ownership by returning the old pointer.
