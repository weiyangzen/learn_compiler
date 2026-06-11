# Research: sources/bpf-next/fs/freevxfs/vxfs_olt.h

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/freevxfs/vxfs_olt.h`
- Purpose: defines on-disk OLT header and record layouts plus type constants.
- Important symbols: `VXFS_OLT_MAGIC`, `VXFS_OLT_FSHEAD`, `VXFS_OLT_ILIST`, `struct vxfs_olt`, `struct vxfs_oltcommon`, `struct vxfs_oltfshead`, `struct vxfs_oltilist`.
- Dependencies/integration: parsed by `vxfs_olt.c`.
- Risks: comments imply version-/port-specific variance; only a subset of entry types is actively consumed by this driver.
- Study notes: the OLT is essentially the VxFS metadata directory for global objects.
