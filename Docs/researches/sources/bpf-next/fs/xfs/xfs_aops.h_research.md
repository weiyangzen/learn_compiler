# Research: sources/bpf-next/fs/xfs/xfs_aops.h

Source group: `group-003699-f119a1190e01`
Grouped report: `Docs/researches/groups/group-003699-f119a1190e01_research.md`

## `sources/bpf-next/fs/xfs/xfs_aops.h`
- Purpose: declarations for XFS address-space ops and a few shared helpers.
- Important symbols: `xfs_address_space_operations`, `xfs_dax_aops`, `xfs_setfilesize`, `xfs_end_bio`.
- Dependencies: XFS inode/bio types, VFS `address_space_operations`.
- Integration role: shared header for VM/I/O code paths.
- Risks: minimal; mostly linkage surface.
- Study notes: this header is small because most writeback policy stays internal to `xfs_aops.c`.
