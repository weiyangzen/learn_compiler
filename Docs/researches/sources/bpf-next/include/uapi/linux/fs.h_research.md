# Research: sources/bpf-next/include/uapi/linux/fs.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/fs.h`
- Purpose: core filesystem UAPI umbrella: generic ioctls, inode/xattr flags, clone/dedupe/trim structs, block-device ioctls, rw flags, pagemap and `/proc/<pid>/maps` query ABIs, and generic shutdown flags.
- Important symbols: `FS_IOC_*`, `BLK*` ioctls, `struct file_clone_range`, `fstrim_range`, `fsxattr`, `file_attr`, `logical_block_metadata_cap`, `file_dedupe_range*`, inode flag bits `FS_*_FL`, `RWF_*`, `pm_scan_arg`, `procmap_query`, and `FS_IOC_SHUTDOWN`.
- Dependencies/integration/risk: central include that pulls in limits, mount, fscrypt, fiemap, and types; it mixes stable generic ABI with newer procfs and logical-block-metadata interfaces. Study note: many filesystem-specific headers build directly on these generic constants and structs.
