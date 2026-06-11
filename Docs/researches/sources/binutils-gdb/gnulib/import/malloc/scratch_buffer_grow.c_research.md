# Research: sources/binutils-gdb/gnulib/import/malloc/scratch_buffer_grow.c

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/malloc/scratch_buffer_grow.c`
Implements non-preserving growth for scratch buffers. It doubles `buffer->length`, frees the old storage first, guards overflow by checking `new_length >= old_length`, then mallocs and either installs the heap buffer or resets to inline storage with `ENOMEM`. Risk: contents are intentionally discarded, and failure destroys previous heap contents rather than preserving them.
