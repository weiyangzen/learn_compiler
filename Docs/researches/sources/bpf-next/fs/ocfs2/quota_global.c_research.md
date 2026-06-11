# Research: sources/bpf-next/fs/ocfs2/quota_global.c

Source group: `group-003646-fe97bd3f8834`
Grouped report: `Docs/researches/groups/group-003646-fe97bd3f8834_research.md`

## `sources/bpf-next/fs/ocfs2/quota_global.c`
- Purpose: Implements OCFS2’s cluster-aware global quota file path: on-disk/global dquot serialization, raw quota-file I/O, quota info read/write, dquot acquire/release, periodic sync, and integration with VFS quota ops.
- Important symbols: `ocfs2_global_disk2memdqb()` / `ocfs2_global_mem2diskdqb()` translate between `struct ocfs2_global_disk_dqblk` and `struct dquot`; `ocfs2_quota_read()` / `ocfs2_quota_write()` bypass pagecache and operate via extent mapping plus physical block I/O; `ocfs2_lock_global_qf()` / `ocfs2_unlock_global_qf()` combine inode cluster lock, `i_rwsem`, and `ip_alloc_sem`; `__ocfs2_sync_dquot()` merges local delta state into the global tree and updates grace timers; `qsync_work_fn()` periodically scans active dquots; `ocfs2_quota_operations` exports the filesystem’s dquot hooks.
- Dependencies/configuration: Relies on quota core (`dquot`, `dqio_sem`, `qtree_*`, `sb_dqinfo()`), OCFS2 journaling (`ocfs2_start_trans`, `ocfs2_journal_access_dq`, `ocfs2_commit_trans`), cluster/inode locks, extent mapping, ECC validation, delayed work, and local quota helpers from `quota_local.c`.
- Integration role: This is the authoritative shared-quota side for clustered quota accounting. Local quota files accumulate node-local deltas, and this file serializes convergence into the global quota tree plus global metadata block.
- Risks: Lock ordering is intentionally complex and deadlock-sensitive; several paths require “transaction not already started” or “caller holds cluster lock” invariants; short reads/writes are escalated to `-EIO`; `ocfs2_mark_dquot_dirty()` has a deliberate hack to avoid grabbing the global lock when a transaction already exists; release/acquire paths must keep global `dq_use_count` and local file lifetime in sync.
- Study notes: Read the top-of-file locking comment first; then trace `ocfs2_acquire_dquot()`, `__ocfs2_sync_dquot()`, and `ocfs2_release_dquot()` as the core lifecycle; periodic sync via `dquot_scan_active()` explains how local and global state eventually reconcile.
