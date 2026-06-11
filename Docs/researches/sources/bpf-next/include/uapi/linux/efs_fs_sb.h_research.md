# Research: sources/bpf-next/include/uapi/linux/efs_fs_sb.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/efs_fs_sb.h`
- Defines EFS on-disk superblock layout and in-memory helper state: magic constants, `struct efs_super` with big-endian disk fields, and `struct efs_sb_info` with host-endian cached values.
- Integration is filesystem parsing/mount code for SGI EFS; the main risks are endianness conversion, checksum/magic validation, and respecting fields like `fs_spare` and replicated-superblock metadata as on-disk ABI.
