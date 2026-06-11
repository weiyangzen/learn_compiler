# Research: sources/bpf-next/fs/omfs/bitmap.c

Source group: `group-003648-9f5d130383d8`
Grouped report: `Docs/researches/groups/group-003648-9f5d130383d8_research.md`

## `sources/bpf-next/fs/omfs/bitmap.c`
- Purpose: in-memory/on-disk free-space bitmap accounting and allocation.
- Important symbols: `omfs_count_free`, `omfs_allocate_block`, `omfs_allocate_range`, and `omfs_clear_range`; internal helpers `count_run` and `set_run` scan and mutate bitmap runs across bitmap blocks.
- Dependencies: uses `OMFS_SB(sb)` state, `clus_to_blk()` translation, `sb_bread`, Linux bitops, and `s_bitmap_lock` for serialization.
- Integration role: shared allocator for both inode/system blocks and file data; updates both cached bitmap copies (`s_imap`) and persistent bitmap blocks when present.
- Risks: allocation/free code assumes bitmap backing exists and is readable when `s_bitmap_ino > 0`; `set_run()` mutates incrementally across blocks, so I/O failure mid-run can leave partial on-disk updates after cached bits changed.
- Study notes: OMFS allocation policy is simple first-fit run search over the cached bitmap. `min_request`/`max_request` lets inode allocation demand exact mirror counts while file growth can accept smaller runs.
