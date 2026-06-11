# Research: sources/bpf-next/fs/freevxfs/vxfs_inode.h

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/freevxfs/vxfs_inode.h`
- Purpose: defines on-disk and in-memory VxFS inode formats, extent formats, and helper macros for organization/type interpretation.
- Important symbols: `VXFS_ISIZE`, `VXFS_NDADDR`, `VXFS_NTYPED`, typed extent header masks/shifts, `struct vxfs_dinode`, `struct vxfs_inode_info`, `struct vxfs_ext4`, `struct vxfs_typed`, `VXFS_INO()`.
- Dependencies/integration: central ABI/header for inode decode, bmap logic, immediate-data reads, and mount-time metadata traversal.
- Risks: organization unions are layout-critical; incorrect endianness handling or misuse of `vdi_*` aliases would corrupt interpretation of the same bytes across file kinds.
- Study notes: `vxfs_inode_info` embeds `struct inode`, and the slab cache in `vxfs_super.c` usercopy-enables only the inline immediate-data region.
