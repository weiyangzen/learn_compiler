# Research: sources/bpf-next/fs/freevxfs/vxfs_fshead.c

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/freevxfs/vxfs_fshead.c`
- Purpose: reads the VxFS fileset header inode and extracts structural and primary fileset header records to locate inode-list metadata.
- Important symbols: `vxfs_getfsh()`, `vxfs_read_fshead()`.
- Dependencies/integration: uses `vxfs_blkiget()` for early inode access, `vxfs_bread()` for header blocks, `struct vxfs_fsh` layout from `vxfs_fshead.h`, and fills `vxfs_sb_info::{vsi_fship,vsi_stilist,vsi_ilist}`.
- Risks: heavily validation-driven; wrong inode types or missing headers abort mount with `-EINVAL`; cleanup paths are manual and important because several metadata inodes are allocated incrementally.
- Study notes: this is the second-stage metadata bootstrap after OLT parsing; it transitions from extent/inode-number discovery into live inode objects for the inode lists.
