# Research: sources/binutils-gdb/gnulib/import/malloc/scratch_buffer.h

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/malloc/scratch_buffer.h`
Declares the scratch-buffer abstraction: stack-backed by default (`__space` is 1024 bytes, `max_align_t`-aligned) with optional heap growth. Important APIs are `scratch_buffer_init`, `scratch_buffer_free`, `scratch_buffer_grow`, `scratch_buffer_grow_preserve`, `scratch_buffer_set_array_size`, and `scratch_buffer_dupfree`, all thin inline wrappers around `__libc_*` functions with hidden-proto hooks. Study note: the contract explicitly allows failure paths that free/reset the old buffer while keeping it safe to `scratch_buffer_free`.
