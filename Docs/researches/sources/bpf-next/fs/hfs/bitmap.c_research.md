# Research: sources/bpf-next/fs/hfs/bitmap.c

Source group: `group-003590-c61a0bf704f9`
Grouped report: `Docs/researches/groups/group-003590-c61a0bf704f9_research.md`

## `sources/bpf-next/fs/hfs/bitmap.c`
- Purpose: HFS allocation bitmap search and update routines.
- Important symbols/config: `hfs_find_set_zero_bits()` both locates and marks a run of free bits, `hfs_vbm_search_free()` wraps it with `bitmap_lock` and free-block accounting, and `hfs_clear_vbm_bits()` frees ranges back to the volume bitmap.
- Dependencies/integration/risk/study notes: integrates with `HFS_SB(sb)->bitmap`, `bitmap_lock`, `free_ablocks`, and `hfs_bitmap_dirty()`; the scanner intentionally reads in 32-bit chunks and may read past the logical bit-count boundary, so correctness depends on aligned in-memory bitmap layout.
