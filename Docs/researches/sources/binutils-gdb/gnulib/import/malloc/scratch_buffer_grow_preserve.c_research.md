# Research: sources/binutils-gdb/gnulib/import/malloc/scratch_buffer_grow_preserve.c

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/malloc/scratch_buffer_grow_preserve.c`
Implements preserving growth for scratch buffers. It doubles the size, either allocates/copies from inline storage or `realloc`s an existing heap buffer, and on heap `realloc` failure it frees the old heap block and reinitializes the buffer. Integration mirrors the header’s contract; the important study note is that “preserve” only applies on success, not on failure.
