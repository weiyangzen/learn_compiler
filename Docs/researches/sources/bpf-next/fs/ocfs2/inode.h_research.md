# Research: sources/bpf-next/fs/ocfs2/inode.h

Source group: `group-003644-cbb8b138dfb2`
Grouped report: `Docs/researches/groups/group-003644-cbb8b138dfb2_research.md`

## `sources/bpf-next/fs/ocfs2/inode.h`
- Purpose: defines `struct ocfs2_inode_info`, inode-private flags, and the public inode API used across OCFS2.
- Important symbols/config: `ocfs2_inode_info` embeds three cluster lock resources, allocation/xattr semaphores, metadata cache, extent map, reservation state, transaction ids for fsync/datasync, and orphan/deferred-IO tracking; `OCFS2_INODE_*` flags encode system-file, deleted, maybe-orphaned, direct-IO orphan, and orphan-dir-skip state.
- Dependencies/integration: ties VFS `struct inode` to OCFS2 via `OCFS2_I()` and `INODE_CACHE()`; exports helpers for `ocfs2_iget()`, revalidation, mark-dirty, read/validate inode blocks, and reflink detection via `ocfs2_is_refcount_inode()`.
- Risks/study notes: many fields are lock-sensitive (`ip_lock`, `ip_alloc_sem`, `ip_io_mutex`); `ocfs2_inode_sector_count()` derives `i_blocks` from cluster size assumptions; `OCFS2_FI_FLAG_*` alter `ocfs2_iget()` behavior for system files, orphan recovery, and filecheck modes.
