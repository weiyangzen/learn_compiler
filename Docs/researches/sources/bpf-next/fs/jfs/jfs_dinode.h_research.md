# Research: sources/bpf-next/fs/jfs/jfs_dinode.h

Source group: `group-003599-93802da2ac4f`
Grouped report: `Docs/researches/groups/group-003599-93802da2ac4f_research.md`

## `sources/bpf-next/fs/jfs/jfs_dinode.h`
- Purpose: on-disk inode schema for JFS. `struct dinode` lays out the 512-byte disk inode, including base POSIX metadata, ACL/EA descriptors, directory table/dtree root overlays, xtree root, inline special-file data, fast symlink area, and inline EA storage.
- Dependencies/integration/risk: this is ABI-critical on-disk format definition; macros like `di_xtroot`, `di_fastsymlink`, `INLINEEA`, and `JFS_*_FL` map C accessors onto union overlays and mode bits. Main risk is layout sensitivity: any misunderstanding of aliasing or field reuse can corrupt disk interpretation.
