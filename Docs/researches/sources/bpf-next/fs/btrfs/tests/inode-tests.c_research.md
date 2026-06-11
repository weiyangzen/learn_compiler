# Research: sources/bpf-next/fs/btrfs/tests/inode-tests.c

Source group: `group-003545-19868a15e0b0`
Grouped report: `Docs/researches/groups/group-003545-19868a15e0b0_research.md`

## `sources/bpf-next/fs/btrfs/tests/inode-tests.c`
- Purpose: tests `btrfs_get_extent()` mapping semantics over a deliberately complex synthetic file layout, plus delalloc extent-accounting behavior.
- Important symbols: `insert_extent()` and `setup_file_extents()` manually populate a dummy leaf with inline, regular, hole, prealloc, partially written prealloc, compressed, and implied-hole file extents. `test_btrfs_get_extent()` then walks the layout and validates returned `extent_map` fields such as `disk_bytenr`, `len`, `offset`, compression flags, and hole handling. `test_hole_first()` checks a leading-hole case. `test_extent_accounting()` stresses `outstanding_extents` bookkeeping as delalloc regions are split, merged, and cleared.
- Dependencies: uses inode/root/fs helpers, raw file-extent-item insertion into a dummy leaf, `btrfs_get_extent()`, extent-map helpers, compression flags, and delalloc io-tree operations.
- Integration role: combines tree-item interpretation and inode extent-cache semantics into a high-value regression suite for read mapping and writeback accounting.
- Risks: expectations are tightly coupled to the exact synthetic layout documented in comments; inline and hole semantics intentionally depend on current `btrfs_get_extent()` behavior, including returning requested-length holes in some cases.
- Study notes: read the large layout comment first; it is the key to every subsequent assertion. The file doubles as a compact reference for how Btrfs maps inline, regular, prealloc, compressed, and hole regions into `extent_map` results.
