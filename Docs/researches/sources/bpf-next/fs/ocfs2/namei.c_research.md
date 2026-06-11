# Research: sources/bpf-next/fs/ocfs2/namei.c

Source group: `group-003645-6087a2514463`
Grouped report: `Docs/researches/groups/group-003645-6087a2514463_research.md`

## `sources/bpf-next/fs/ocfs2/namei.c`
Purpose: implements OCFS2 directory inode operations for lookup, create, mkdir, mknod, link, unlink/rmdir, rename, symlink creation, and orphan-directory transitions needed for clustered delete/recovery semantics.

Important symbols/configuration:
- `ocfs2_dir_iops` wires VFS ops to OCFS2 handlers.
- `ocfs2_lookup()` resolves dentries under cluster inode lock, clears `OCFS2_INODE_MAYBE_ORPHANED`, and attaches OCFS2 dentry lock/gen state.
- `ocfs2_mknod()` / `__ocfs2_mknod_locked()` allocate inode metadata, quota/xattr/ACL state, start a journal transaction, materialize the on-disk `ocfs2_dinode`, then add the directory entry.
- `ocfs2_link()`, `ocfs2_unlink()`, `ocfs2_rename()` perform multi-inode operations with explicit cluster locking, journal credits, and orphan-directory handling.
- Symlink path splits between inline fast symlinks and block-backed symlinks via `ocfs2_fast_symlink_chars()` and `ocfs2_create_symlink_data()`.
- Orphan helpers: `ocfs2_prepare_orphan_dir()`, `ocfs2_orphan_add()`, `ocfs2_orphan_del()`, `ocfs2_create_inode_in_orphan()`, `ocfs2_add_inode_to_orphan()`, `ocfs2_del_inode_from_orphan()`, `ocfs2_mv_orphaned_inode_to_new()`.

Dependencies:
- Core OCFS2 state and on-disk types from `ocfs2.h` / `ocfs2_fs.h`.
- Directory manipulation and lookup result objects from `dir.h`.
- Cluster locking and rename serialization from `dlmglue.h`.
- Journaling via `journal.h`; allocation via `alloc.h` / `suballoc.h`; inode helpers via `inode.h`; dentry lock attachment via `dcache.h`; xattr/ACL/security via `xattr.h` and `acl.h`.
- Heavy tracepoint instrumentation via `ocfs2_trace.h`.

Integration role:
- This is the VFS-facing mutation layer for clustered namespace operations.
- It bridges Linux inode/dentry lifecycle with OCFS2-specific journaling, distributed locking, quota, and orphan recovery.
- It also encodes the invariant that namespace-visible inodes must not remain flagged orphaned.

Risks:
- Lock ordering is subtle: `ocfs2_double_lock()` mixes ancestry checks and block-number ordering to avoid deadlock; rename adds a filesystem-wide rename lock for cross-directory directory moves.
- Error paths are dense; many paths require coordinated rollback of link counts, quota reservations, dentry locks, and orphan state.
- Metadata updates often rely on separate in-memory and on-disk link-count changes staying aligned.
- Cluster races are explicitly handled in lookup/unlink/rename by revalidating directory entries against `ip_blkno`; missing one such check would be correctness-critical.

Study notes:
- Read `ocfs2_rename()` as the most complete example of OCFS2 namespace transaction choreography.
- Track the distinction between VFS `inode->i_nlink` and on-disk `ocfs2_dinode` link fields via `ocfs2_set_links_count()`.
- Orphan-dir names are deterministic block-number hex strings, optionally prefixed with `dio-` for append-DIO orphan tracking.
