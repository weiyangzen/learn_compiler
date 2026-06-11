# Research: sources/bpf-next/fs/ocfs2/quota.h

Source group: `group-003645-6087a2514463`
Grouped report: `Docs/researches/groups/group-003645-6087a2514463_research.md`

## `sources/bpf-next/fs/ocfs2/quota.h`
Purpose: defines OCFS2 in-memory quota state and the quota subsystem interface used by the filesystem.

Important symbols/configuration:
- `OCFS2_MAXQUOTAS 2`.
- Runtime structs: `struct ocfs2_dquot`, `struct ocfs2_recovery_chunk`, `struct ocfs2_quota_recovery`, `struct ocfs2_mem_dqinfo`, `struct ocfs2_quota_chunk`.
- `OCFS2_DQUOT()` container helper.
- Exported caches/ops: `ocfs2_dquot_cachep`, `ocfs2_qf_chunk_cachep`, `ocfs2_global_ops`, `ocfs2_quota_operations`, `ocfs2_quota_format`.
- APIs for quota recovery, I/O, global lock management, dquot sync/release, and local/global quota-file manipulation.

Dependencies:
- VFS quota headers, slab/list helpers, `dqblk_qtree.h`, and OCFS2 core state from `ocfs2.h`.

Integration role:
- `namei.c` depends on quota initialization/allocation/freeing during create/symlink/link/unlink flows, and this header describes the richer subsystem state behind those calls.
- Ties quota recovery into OCFS2 per-slot recovery and lock infrastructure.

Risks:
- Quota state mixes VFS dquot lifetime, cluster synchronization, delayed work, and on-disk local/global quota files.
- `dq_use_count`, original-space counters, and recovery chunk bitmaps imply complex reconciliation paths after failures.

Study notes:
- For namespace operations, the most relevant connection is that inode creation/deletion paths call VFS quota entry points; this header shows OCFS2 maintains extra per-slot/global bookkeeping behind that interface.
