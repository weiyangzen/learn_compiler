# Research: sources/bpf-next/fs/efs/dir.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/efs/dir.c`
- Purpose: directory iteration and directory inode/file ops for EFS.
- Important symbols: `efs_readdir()`, `efs_dir_operations`, and `efs_dir_inode_operations`.
- Dependencies/integration: uses `sb_bread()` plus `efs_bmap()` to walk EFS directory blocks, validates `EFS_DIRBLK_MAGIC`, and emits entries with `dir_emit()`.
- Risks: relies on `inode->i_blocks` as directory block count and trusts on-disk slot bookkeeping except for a few sanity checks. `ctx->pos` encodes both block number and slot number.
- Study notes: EFS directories are slot-based within fixed-size 512-byte blocks; `ctx->pos >> EFS_DIRBSIZE_BITS` chooses block, low 8 bits choose slot.
