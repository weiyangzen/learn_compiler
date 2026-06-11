# Research: sources/bpf-next/fs/ocfs2/locks.c

Source group: `group-003644-cbb8b138dfb2`
Grouped report: `Docs/researches/groups/group-003644-cbb8b138dfb2_research.md`

## `sources/bpf-next/fs/ocfs2/locks.c`
- Purpose: clustered userspace file-locking support for flock and POSIX locks.
- Important symbols/config: `ocfs2_flock()` routes BSD locks either to plain VFS locking in local mode or to cluster-aware `ocfs2_do_flock()` / `ocfs2_do_funlock()`; `ocfs2_lock()` forwards POSIX byte-range locks to `ocfs2_plock()` keyed by inode block number.
- Dependencies/integration: uses `struct ocfs2_file_private` flock lock resource, `ocfs2_file_lock/unlock()`, and DLM plock connection state; mount options `OCFS2_MOUNT_LOCALFLOCKS` and `ocfs2_mount_local()` disable cluster flocking.
- Risks/study notes: flock conversion is explicitly non-atomic because an existing cluster lock may be dropped before reacquiring at a new level; per-file `fp_mutex` is the main serialization point.
