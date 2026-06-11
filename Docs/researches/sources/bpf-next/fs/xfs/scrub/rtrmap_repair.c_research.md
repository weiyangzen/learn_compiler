# Research: sources/bpf-next/fs/xfs/scrub/rtrmap_repair.c

Source group: `group-003697-9a1fa23002b3`
Grouped report: `Docs/researches/groups/group-003697-9a1fa23002b3_research.md`

## `sources/bpf-next/fs/xfs/scrub/rtrmap_repair.c`
Purpose: rebuild the realtime rmap btree by scanning realtime file data forks plus CoW staging extents, maintaining a live shadow rtrmap tree during inode scan, then staging a new metadir-inode btree and freeing old blocks. Important symbols are `struct xrep_rtrmap`, `xrep_rtrmap_stash`, realtime inode scanners, live update hook `xrep_rtrmapbt_live_update`, old-block tracking in `old_rtrmapbt_blocks`, and build path `xrep_rtrmap_build_new_tree`; risks/study notes: it mirrors AG rmap repair but is narrower because only realtime data-fork mappings matter, and correctness hinges on hooking live updates before dropping rtgroup locks for the filesystem-wide iscan.
