# Research: sources/bpf-next/fs/ntfs/bitmap.c

Source group: `group-003630-fc9d3f04c427`
Grouped report: `Docs/researches/groups/group-003630-fc9d3f04c427_research.md`

## `sources/bpf-next/fs/ntfs/bitmap.c`
- Purpose: bitmap manipulation for NTFS allocation maps, plus filesystem trim/discard support.
- Important symbols/configuration: `ntfs_trim_fs()` scans the cluster bitmap for zero-bit ranges and issues `blkdev_issue_discard()` on discard-aligned free extents; `__ntfs_bitmap_set_bits_in_run()` sets or clears arbitrary bit runs across folios and includes rollback-on-failure support.
- Dependencies: Linux bitops, block discard interfaces, folio/page-cache APIs, and NTFS helpers such as `ntfs_get_locked_folio()` and `ntfs_set_lcn_empty_bits()`.
- Integration role: the allocator and free-space accounting depend on this code to reflect cluster usage correctly, and discard support depends on accurate bitmap reads.
- Risks: partial-update rollback is best-effort only; if rollback fails the volume is marked inconsistent. The code mutates bitmap pages manually across page boundaries, so off-by-one mistakes would be high impact. `ntfs_trim_fs()` assumes bitmap interpretation matches free-cluster semantics exactly.
- Study notes: pay attention to units: bit index = cluster index, folio index = `(bit >> (3 + PAGE_SHIFT))`. The `FILE_Bitmap` special-case hooks update in-memory free-space summaries alongside on-disk bits.
