# Research: sources/bpf-next/fs/xfs/scrub/bmap.c

Source group: `group-003693-60bb3fdb445b`
Grouped report: `Docs/researches/groups/group-003693-60bb3fdb445b_research.md`

## `sources/bpf-next/fs/xfs/scrub/bmap.c`

Purpose: Scrubs inode fork block mappings for data, attr, and CoW forks by validating fork format, bmap/bmbt records, cross-referencing rmaps, and optionally checking rmaps back against mappings.

Important symbols/configuration:
- `xchk_setup_inode_bmap` acquires inode/IO/MMAP locks, drains DIO, flushes dirty pages, optionally breaks layouts and invalidates pagecache for repair, then allocates scrub transaction.
- `struct xchk_bmap_info` tracks fork type, realtime/shared status, cursor state, and whether extent cache was loaded.
- `xchk_bmap_btree` validates on-disk bmap btree structure and compares records against in-core extent cache.
- `xchk_bmap_iext_iter` merges adjacent contiguous incore extents for efficient xref checks and may mark the inode for preening if mappings could be represented more compactly.
- `xchk_bmap_iextent_xref` / `_rt_iextent_xref` validate ownership, free-space exclusion, inode-chunk exclusion, rmap match, shared/CoW state.
- `xchk_bmap_check_rmaps` scans all AGs or rtgroups to ensure “empty-looking” forks really have no rmaps.

Dependencies/integration:
- Uses inode extent APIs (`xfs_iext_*`, `xfs_iread_extents`), bmap btree cursors, rmap/refcount cross-reference helpers, rtgroup helpers, and scrub health/zapped-file checks.
- Integrates with fork-specific entrypoints `xchk_bmap_data`, `xchk_bmap_attr`, `xchk_bmap_cow`.

Risks:
- Fork-format handling is nuanced: attr/data/CoW forks allow different formats and different unwritten/shared semantics.
- Reverse-checking rmaps is only enabled for suspicious empty forks; false assumptions there affect zapped-fork detection.
- Shared data-fork extents on reflink inodes require range-based rmap lookup rather than exact single-owner lookup.

Study notes:
- The scrub flow is: verify btree if present, then walk the in-core extent map unconditionally, then optionally sweep rmaps to prove emptiness cases.
- The merged-iext iterator is a key optimization and changes how rmap exact-match checks are reasoned about.
