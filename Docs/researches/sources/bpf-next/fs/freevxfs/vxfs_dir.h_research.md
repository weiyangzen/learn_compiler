# Research: sources/bpf-next/fs/freevxfs/vxfs_dir.h

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/freevxfs/vxfs_dir.h`
- Purpose: defines on-disk directory block and directory-entry layout plus size/alignment macros.
- Important symbols: `struct vxfs_dirblk`, `struct vxfs_direct`, `VXFS_NAMELEN`, `VXFS_DIRLEN()`, `VXFS_DIRBLKOV()`.
- Dependencies/integration: consumed by directory lookup/readdir logic in `vxfs_lookup.c`; endian conversion of header fields relies on `fs16_to_cpu()`.
- Risks: fixed-size `d_name[256]` and record-length traversal mean malformed records can destabilize iteration if upstream validation is weak.
- Study notes: the hash-chain fields exist but Linux driver comments say the hash is not used for acceleration here.
