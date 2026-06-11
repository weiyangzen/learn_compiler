# Research: sources/bpf-next/fs/hfsplus/bitmap.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfsplus/bitmap.c`
- Purpose: HFS+ allocation-file bit allocator/freeer.
- Important symbols: `hfsplus_block_allocate()` scans bitmap pages for a run of free bits near a goal and marks them allocated; `hfsplus_block_free()` clears a range of bits and updates free-block counts.
- Dependencies/integration: operates on `alloc_file->i_mapping`, guarded by `alloc_mutex`, and dirties MDB state through `hfsplus_mark_mdb_dirty()`. Used by extent growth/truncate paths.
- Risks/study notes: this is raw bitmap manipulation on big-endian `__be32` words with page-crossing scans and partial-word masks, so bit numbering matters. Error handling during page I/O logs critical failures and returns `-EIO`, which can strand allocation state if higher layers are not careful.
