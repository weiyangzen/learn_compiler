# Research: sources/bpf-next/fs/freevxfs/vxfs.h

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/freevxfs/vxfs.h`
- Purpose: primary on-disk and in-core superblock/types header for the VxFS driver.
- Important symbols: `VXFS_SUPER_MAGIC`, `VXFS_ROOT_INO`, `struct vxfs_sb`, `struct vxfs_sb_info`, byte-order helpers `fs16_to_cpu()/fs32_to_cpu()/fs64_to_cpu()`, mode constants `VXFS_IF*`, org-type constants `VXFS_ORG_*`, and `VXFS_SBI()`.
- Dependencies/integration: all VxFS code depends on this for endian-safe decoding and type tests; `vxfs_sb_info` stores discovered metadata inodes and OLT/fshead locations.
- Risks: many disk fields are declared but only partially used; driver behavior depends on `byte_order` being established correctly during mount; internal-only VxFS inode types must not leak as normal VFS modes.
- Study notes: the mode/type scheme is VxFS-specific and separate from Unix `S_IF*`; conversion to Linux types happens later in inode instantiation.
