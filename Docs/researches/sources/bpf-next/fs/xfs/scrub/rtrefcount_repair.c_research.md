# Research: sources/bpf-next/fs/xfs/scrub/rtrefcount_repair.c

Source group: `group-003697-9a1fa23002b3`
Grouped report: `Docs/researches/groups/group-003697-9a1fa23002b3_research.md`

## `sources/bpf-next/fs/xfs/scrub/rtrefcount_repair.c`
Purpose: rebuild the realtime refcount btree by deriving shared extents from realtime rmap overlap, collecting CoW staging extents, bulk-loading a new metadir-inode btree, and freeing old rtrefcountbt blocks found from data-device rmaps. Important symbols are `struct xrep_rtrefc`, `xrep_rtrefc_find_refcounts`, `xrep_rtrefc_scan_ag`, `xrep_rtrefc_stash`, `xrep_rtrefc_sort_records`, and `xrep_rtrefc_build_new_tree`; dependencies include per-AG scans for old-block ownership, rtgroup cursors, `rcbag`, `xfarray`, and metadir-aware `xrep_newbt`; study note: unlike AG refcount repair, old btree blocks live on the data device and are tracked via `xfsb_bitmap`.
