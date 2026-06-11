# Research: sources/bpf-next/fs/iomap/swapfile.c

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/iomap/swapfile.c`
Purpose: validates and translates iomap extents into swap extents during swapfile activation. Important symbols: `struct iomap_swapfile_info`, `iomap_swapfile_add_extent()`, `iomap_swapfile_iter()`, `iomap_swapfile_activate()`. Dependencies/integration: requires `vfs_fsync()` first, then scans with `iomap_iter(IOMAP_REPORT)` and feeds `add_swap_extent()` / `swap_info_struct`. Risks/study notes: rejects inline, dirty, shared, unallocated, and cross-device mappings; only page-aligned physical ranges count, and extent coalescing ignores written vs unwritten distinctions because swap only needs stable backing.
