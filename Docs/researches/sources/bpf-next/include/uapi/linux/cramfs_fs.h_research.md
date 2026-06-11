# Research: sources/bpf-next/include/uapi/linux/cramfs_fs.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/cramfs_fs.h`
Purpose: on-disk format definitions for cramfs, including inode bitfields, superblock, feature flags, and block-pointer flags. Important symbols: `struct cramfs_inode`, `struct cramfs_super`, `CRAMFS_*_WIDTH`, `CRAMFS_MAXPATHLEN`, `CRAMFS_FLAG_*`, `CRAMFS_SUPPORTED_FLAGS`, and block flags like `CRAMFS_BLK_FLAG_UNCOMPRESSED`. Dependencies/integration: includes `linux/types.h` and `linux/magic.h`; consumed by filesystem tools and kernel mount/parsing code. Risks/study notes: bitfield layout is ABI-sensitive and compiler-dependent in principle, so cross-tooling should be careful; several values are shifted/stored in compacted units, and comments document derived limits that parsers should follow.
