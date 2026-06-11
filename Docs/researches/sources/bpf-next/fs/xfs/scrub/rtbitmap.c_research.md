# Research: sources/bpf-next/fs/xfs/scrub/rtbitmap.c

Source group: `group-003697-9a1fa23002b3`
Grouped report: `Docs/researches/groups/group-003697-9a1fa23002b3_research.md`

## `sources/bpf-next/fs/xfs/scrub/rtbitmap.c`
Purpose: scrub the realtime bitmap inode, its geometry fields, and the free-space records implied by `xfs_rtalloc_query_all`, while cross-checking free ranges against realtime rmap/refcount metadata. Important flow is `xchk_setup_rtbitmap` -> `xchk_rtbitmap` -> `xchk_rtbitmap_check_extents`/`xchk_rtbitmap_rec`; dependencies include rtgroup locking, live-inode install, quota attach, metadata-fork scrub, and xref helpers such as `xchk_xref_has_no_rt_owner`; risks/study notes: geometry is computed only after locking to avoid growfsrt races, mappings must all be written extents, and zoned RT devices bypass free-space bit probing in `xchk_xref_is_used_rt_space`.
