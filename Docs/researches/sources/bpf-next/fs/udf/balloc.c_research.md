# Research: sources/bpf-next/fs/udf/balloc.c

Source group: `group-003679-6c6927028da1`
Grouped report: `Docs/researches/groups/group-003679-6c6927028da1_research.md`

## `sources/bpf-next/fs/udf/balloc.c`
- Implements UDF block allocation and freeing for both supported free-space representations: bitmap-backed and unallocated-space-table-backed partitions.
- Important public entry points are `udf_free_blocks()`, `udf_prealloc_blocks()`, and `udf_new_block()`. Internal backends are split into `udf_bitmap_*` and `udf_table_*` families, with `load_block_bitmap()` / `read_block_bitmap()` handling cached bitmap validation.
- Dependencies include `udf_sb_info` partition metadata, `udf_inode_info`, bitops, overflow checking, extent walkers (`udf_next_aext`, `udf_write_aext`, `__udf_add_aext`), and logical-volume integrity updates via `udf_add_free_space()`.
- Integration role: this is the allocator used by inode creation, extent growth, preallocation, and truncate/free paths elsewhere in UDF.
- Risks: bitmap free path logs double-free-ish conditions (`udf_set_bit()` already set) but still updates free-space accounting; table-free logic is complex and mutates extent descriptors while holding `s_alloc_mutex`, so corruption handling is delicate.
- Study notes: in the bitmap backend, “free” bits are set and allocation clears them. The table backend edits unallocated extents directly, including stealing a block to create an indirect extent when descriptor space runs out.
