# Research: sources/bpf-next/fs/ocfs2/dlmglue.c

Source group: `group-003643-4aa65ffcfd6e`
Grouped report: `Docs/researches/groups/group-003643-4aa65ffcfd6e_research.md`

## `sources/bpf-next/fs/ocfs2/dlmglue.c`
- Purpose: core OCFS2 distributed lock manager glue. It defines lock resource lifecycle, AST/BAST/unlock callbacks, lock acquisition/release paths, downconvert handling, LVB packing/refresh, debugfs exposure, and DLM session startup/shutdown.
- Important symbols/configuration: `struct ocfs2_lock_res_ops` is the per-lock-type policy table; lock types are wired via static `*_lops` instances. `struct ocfs2_mask_waiter` implements wait-for-flag transitions. `lproto` registers `ocfs2_locking_ast`, `ocfs2_blocking_ast`, and `ocfs2_unlock_ast`. `LOCK_TYPE_REQUIRES_REFRESH` and `LOCK_TYPE_USES_LVB` control refresh/LVB behavior. `CONFIG_OCFS2_FS_STATS` and `CONFIG_DEBUG_LOCK_ALLOC` add stats and lockdep tracking.
- Dependencies: relies heavily on OCFS2 inode/super/file/quota/refcount types from `ocfs2.h` and related headers, DLM APIs like `ocfs2_dlm_lock()/unlock()`, cluster connection management, recovery hooks, metadata cache and extent map invalidation, VFS pagecache helpers, and debugfs/seq_file.
- Integration role: every higher-level OCFS2 lock wrapper in this subset (`rw`, `open`, inode metadata, dentry, flock, qinfo, orphan-scan, trimfs, refcount) funnels through `ocfs2_cluster_lock()` / `__ocfs2_cluster_unlock()`. `file.c`, `export.c`, quota, reflink/refcount, and recovery paths all depend on its correctness for cluster coherency.
- Risks and study notes: this file is race-heavy. Key invariants are encoded in flags like `OCFS2_LOCK_BUSY`, `PENDING`, `BLOCKED`, `QUEUED`, `UPCONVERT_FINISHING`, and `NEEDS_REFRESH`; the `l_pending_gen` commentary is essential to understand the cancel/downconvert race avoidance. The downconvert thread, cancel-convert flow, and refresh arbitration (`ocfs2_should_refresh_lock_res`) are the main areas to study for deadlocks, starvation, and stale-LVB bugs.
