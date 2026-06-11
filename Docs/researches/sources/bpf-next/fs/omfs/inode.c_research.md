# Research: sources/bpf-next/fs/omfs/inode.c

Source group: `group-003648-9f5d130383d8`
Grouped report: `Docs/researches/groups/group-003648-9f5d130383d8_research.md`

## `sources/bpf-next/fs/omfs/inode.c`
- Purpose: superblock parsing, inode read/write/eviction, mount-option parsing, filesystem registration, and root mount setup.
- Important symbols: `omfs_bread` translates filesystem block numbers via `clus_to_blk`; `omfs_new_inode` allocates mirrored inode blocks; `__omfs_write_inode` rewrites the entire on-disk inode header/body and mirrors it; `omfs_iget` instantiates VFS inodes from on-disk records; `omfs_fill_super` validates and mounts the filesystem.
- Dependencies: uses CRC-ITU-T for header checksums, buffer-head block I/O, VFS fs_context parsing, and OMFS-specific metadata structures from `omfs_fs.h`.
- Integration role: central glue for the whole filesystem: mount-time state in `struct omfs_sb_info`, inode lifetime hooks, and module registration via `register_filesystem`.
- Risks: `omfs_evict_inode()` frees exactly `2` blocks for the inode via `omfs_clear_range(..., 2)` while allocation uses `s_mirrors`, so mirror counts other than 2 would leak or underfree; `omfs_fill_super()` does extensive range checks but trusts several on-disk fields after basic validation; writeback mirrors system blocks synchronously only when requested.
- Study notes: mount parsing is modern `fs_context` style despite the old filesystem design. The checksum path in `omfs_update_checksums()` is important because directory mutations rely on later inode writeback to refresh integrity fields.
