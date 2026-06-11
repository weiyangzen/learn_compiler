# Research: sources/bpf-next/fs/omfs/omfs.h

Source group: `group-003648-9f5d130383d8`
Grouped report: `Docs/researches/groups/group-003648-9f5d130383d8_research.md`

## `sources/bpf-next/fs/omfs/omfs.h`
- Purpose: internal OMFS in-memory definitions and cross-file prototypes.
- Important symbols: `struct omfs_sb_info` stores parsed superblock state, cached bitmap pointers, allocation lock, and uid/gid/mask mount options; `clus_to_blk()` performs the filesystem’s cluster-to-buffer-head block translation; `OMFS_SB()` fetches fs-private superblock info.
- Dependencies: includes Linux VFS/module headers plus `omfs_fs.h` for on-disk structures.
- Integration role: shared internal header tying together allocator, directory, file, and inode code.
- Risks: declarations for `omfs_reserve_block` and `omfs_find_empty_block` are present but not implemented in the visible subset, suggesting stale prototypes or missing dead code cleanup.
- Study notes: `s_block_shift` is key: OMFS distinguishes filesystem “blocks” from the smaller Linux buffer-head block size actually used for I/O.
