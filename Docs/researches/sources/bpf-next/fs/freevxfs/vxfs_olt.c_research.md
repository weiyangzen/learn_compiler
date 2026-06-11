# Research: sources/bpf-next/fs/freevxfs/vxfs_olt.c

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/freevxfs/vxfs_olt.c`
- Purpose: parses the Object Location Table (OLT) to discover core filesystem metadata locations needed for mount.
- Important symbols: `vxfs_read_olt()`, `vxfs_get_fshead()`, `vxfs_get_ilist()`, `vxfs_oblock()`.
- Dependencies/integration: uses `struct vxfs_olt*` layouts from `vxfs_olt.h`, fills `vxfs_sb_info::{vsi_fshino,vsi_iext}`, and is called early by `vxfs_fill_super()`.
- Risks: only single-extent OLTs are supported; bad magic or missing required OLT records abort mount; discovery is minimal and ignores other OLT entry types beyond what mount needs.
- Study notes: this is the first metadata bootstrap phase after locating the superblock and setting byte order.
