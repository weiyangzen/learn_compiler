# Research: sources/bpf-next/fs/freevxfs/vxfs_immed.c

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/freevxfs/vxfs_immed.c`
- Purpose: implements pagecache reads for “immediate” VxFS files, where file contents are embedded directly in the inode.
- Important symbols: `vxfs_immed_read_folio()`, `vxfs_immed_aops`.
- Dependencies/integration: uses `vxfs_inode_info.vii_immed` and is selected by `vxfs_iget()` for immediate regular files/directories and some symlinks.
- Risks: assumes folio reads can memcpy directly from the in-inode data region; no bounds checks are visible here beyond higher-level inode sizing assumptions.
- Study notes: this is the key read-path distinction between inline-data objects and block-mapped objects.
