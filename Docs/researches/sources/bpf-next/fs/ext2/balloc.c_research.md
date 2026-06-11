# Research: sources/bpf-next/fs/ext2/balloc.c

Source group: `group-003566-8bd786216679`
Grouped report: `Docs/researches/groups/group-003566-8bd786216679_research.md`

## `sources/bpf-next/fs/ext2/balloc.c`
- Core block allocator and free-space manager for ext2, including block bitmap validation, free-path updates, and reservation-window based allocation heuristics.
- Important symbols: `ext2_get_group_desc()`, `read_block_bitmap()`, `ext2_free_blocks()`, `ext2_new_blocks()`, reservation helpers like `ext2_rsv_window_add()`, `alloc_new_reservation()`, `ext2_try_to_allocate_with_rsv()`, plus sparse-super helpers `ext2_bg_has_super()`/`ext2_bg_num_gdb()`.
- Dependencies/integration: depends on `ext2_sb_info` counters/locks, quota hooks, group descriptors, inode reservation state, and is called from inode mapping/truncation code in `inode.c`.
- Risks/study notes: concurrency is managed with per-group locks and reservation-tree spinlocks; allocator has many corruption guards around system-zone overlap and bitmap consistency; fallback from reservation mode to plain allocation is deliberate and important when reading ENOSPC behavior.
