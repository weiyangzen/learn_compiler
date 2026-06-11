# Research: sources/bpf-next/fs/ocfs2/resize.c

Source group: `group-003646-fe97bd3f8834`
Grouped report: `Docs/researches/groups/group-003646-fe97bd3f8834_research.md`

## `sources/bpf-next/fs/ocfs2/resize.c`
- Purpose: Supports online filesystem growth by extending the last bitmap group or adding a new group descriptor, then updating inode/superblock metadata and backup superblocks.
- Important symbols: `ocfs2_calc_new_backup_super()` marks newly covered backup-super locations in a bitmap group; `ocfs2_update_last_group_and_inode()` is the transactional core for extending the final group and its bitmap inode totals; `ocfs2_update_super_and_backups()` writes the primary superblock last and then mirrors to backups; `ocfs2_group_extend()` grows only the tail of the existing last group; `ocfs2_verify_group_and_input()` / `ocfs2_check_new_group()` validate a new group descriptor; `ocfs2_group_add()` links a new group into the global bitmap chain.
- Dependencies/configuration: Requires OCFS2 global bitmap system inode, group descriptor validation, journal credits, backup-super compatible feature checks, and cluster/inode locking. Rejects operation in emergency/readonly state.
- Integration role: This is the filesystem-resize metadata path for OCFS2’s allocation structures, not generic VFS resizing.
- Risks: Ordering is deliberate: group/inode metadata is journaled first, superblock last; partial failures can leave backup supers stale and rely on fsck; input validation for `group_add` is strict because malformed group descriptors would corrupt allocator topology.
- Study notes: Distinguish the two operations: `group_extend` fills spare capacity in the current last group, while `group_add` links an entirely new group. The comments and rollback paths show what metadata must stay mutually consistent.
