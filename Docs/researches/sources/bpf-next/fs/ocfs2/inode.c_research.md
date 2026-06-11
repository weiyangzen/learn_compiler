# Research: sources/bpf-next/fs/ocfs2/inode.c

Source group: `group-003644-cbb8b138dfb2`
Grouped report: `Docs/researches/groups/group-003644-cbb8b138dfb2_research.md`

## `sources/bpf-next/fs/ocfs2/inode.c`
- Purpose: core OCFS2 inode lifecycle implementation for lookup/load, VFS population, eviction/delete, on-disk inode validation, and inode metadata-cache glue.
- Important symbols/config: `ocfs2_iget()` / `ocfs2_ilookup()` drive cache lookup and `I_NEW` initialization; `ocfs2_populate_inode()` maps `ocfs2_dinode` into VFS state and picks ops tables based on mode and `OCFS2_MOUNT_LOCALFLOCKS` / `ocfs2_mount_local()` / plock support; `ocfs2_mark_inode_dirty()` and `ocfs2_refresh_inode()` synchronize VFS and disk inode fields; `ocfs2_validate_inode_block()` plus filecheck variants implement ECC/signature/generation/block-number checks and limited repair.
- Dependencies/integration: heavily coupled to DLM locking (`ocfs2_inode_lock`, open locks), JBD2 journaling (`ocfs2_start_trans`, `ocfs2_journal_access_di`), orphan handling, xattrs, refcount trees, truncate log, quota, and extent-map/cache layers; exports `ocfs2_inode_caching_ops` for generic metadata-cache code.
- Risks/study notes: deletion path is race-heavy and cluster-aware (`ocfs2_query_inode_wipe`, orphan recovery coordination, `OCFS2_INODE_DELETED`); `ocfs2_read_locked_inode()` has different raw-read vs locked-read validation paths; `CONFIG_LOCKDEP` assigns lock classes for system inodes; filecheck “repair” only fixes a narrow set of inode-block inconsistencies.
