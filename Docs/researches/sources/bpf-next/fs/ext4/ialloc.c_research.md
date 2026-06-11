# Research: sources/bpf-next/fs/ext4/ialloc.c

Source group: `group-003570-09e68ec79afb`
Grouped report: `Docs/researches/groups/group-003570-09e68ec79afb_research.md`

## `sources/bpf-next/fs/ext4/ialloc.c`
- Purpose: manages inode bitmap validation, inode allocation/freeing, allocator heuristics, orphan loading, inode counting, and lazy inode-table zeroing.
- Important symbols/configuration: `ext4_read_inode_bitmap`, `ext4_validate_inode_bitmap`, `ext4_free_inode`, `__ext4_new_inode`, `find_group_orlov`, `find_group_other`, `ext4_mark_inode_used`, `ext4_init_inode_table`. Replay mode `EXT4_FC_REPLAY` disables some bitmap validation/corruption heuristics.
- Dependencies: quota, fscrypt, ACL/xattr/security initialization, journaling, block/inode bitmap checksum helpers, flex-group stats, ext4 group descriptors, and directory hashing (`ext4fs_dirhash`) for Orlov placement.
- Integration role: central allocation layer for new inodes and cleanup of deleted ones. It ties together policy (Orlov / flex_bg locality), on-disk bitmap updates, quota/security initialization, and recovery-time helpers such as `ext4_mark_inode_used`.
- Risks: many paths mix buffer validation, group locks, journal access, and replay exceptions; corruption handling is a major concern. The allocator opens transactions lazily in some cases, which complicates error paths. Recent-delete avoidance in no-journal mode is heuristic and intentionally not strict.
- Study notes: `__ext4_new_inode` is the main allocation pipeline; read it alongside `find_group_orlov` and `ext4_mark_inode_used`. The replay-aware branches show where fast-commit recovery needs looser normal-time validation.
