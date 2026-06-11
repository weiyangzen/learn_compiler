# Research: sources/bpf-next/include/uapi/linux/ext4.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/ext4.h`
- Purpose: ext4-specific ioctl ABI plus ext4-owned structs used by online resize, move extents, fs UUID, superblock tuning, and shutdown/state queries.
- Important symbols: large ioctl set (`EXT4_IOC_*`, `EXT4_IOC32_*`), `struct fsuuid`, `move_extent`, `ext4_new_group_input`, `ext4_tune_sb_params`, tune flag bits, state flags, checkpoint flags, and shutdown flags.
- Dependencies/integration/risk: pulls in generic FS/ioctl/fiemap types from `<linux/fs.h>`, `<linux/fiemap.h>`, etc.; many structs are variable-size or architecture-sensitive, especially the 32-bit compat ioctls. Study note: ext4 reuses generic shutdown numbering but defines ext4-specific flag names.
