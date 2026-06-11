# Research: sources/bpf-next/fs/qnx4/bitmap.c

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/qnx4/bitmap.c`
- Purpose: counts free blocks by scanning the on-disk bitmap inode’s extents.
- Important symbols: `qnx4_count_free_blocks()` derives bitmap start and size from `qnx4_sb(sb)->BitMap`, reads blocks with `sb_bread()`, and uses `memweight()` to count allocated bits.
- Dependencies/config: depends on `qnx4_sb_info` populated during mount and buffer-head block I/O.
- Integration role: supplies `statfs()` free-space reporting in `inode.c`.
- Risks: any bitmap I/O failure stops counting early and returns a partial total; the code trusts superblock-copied bitmap metadata.
- Study notes: `total_free = bytes * BITS_PER_BYTE - memweight(...)` shows the bitmap convention directly: set bits mean used blocks.
