# Research: sources/bpf-next/fs/ext2/Kconfig

Source group: `group-003566-8bd786216679`
Grouped report: `Docs/researches/groups/group-003566-8bd786216679_research.md`

## `sources/bpf-next/fs/ext2/Kconfig`
- Defines ext2 configuration surface and clearly marks the driver as deprecated due to Y2038 timestamp limits.
- Key configs: `EXT2_FS` selects `BUFFER_HEAD` and `FS_IOMAP`; optional `EXT2_FS_XATTR`, `EXT2_FS_POSIX_ACL`, and `EXT2_FS_SECURITY` layer in xattrs, ACLs, and security labels.
- Integration role: build-time feature matrix for the rest of `fs/ext2`; several source files compile different entry points/stubs depending on these options.
- Study note: the help text explicitly positions ext2 as a reference/simple filesystem and recommends ext4 for production compatibility.
