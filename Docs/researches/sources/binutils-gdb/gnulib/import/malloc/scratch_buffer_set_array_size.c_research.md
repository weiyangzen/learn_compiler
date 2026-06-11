# Research: sources/binutils-gdb/gnulib/import/malloc/scratch_buffer_set_array_size.c

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/malloc/scratch_buffer_set_array_size.c`
Implements capacity sizing for an array of `nelem * size` bytes. It performs a half-width fast-path overflow check, preserves the current buffer if already large enough, otherwise frees old storage, allocates the exact new size, and resets to inline storage on failure. Risk: contents are not preserved, and overflow or allocation failure discards prior heap data.
