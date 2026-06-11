# Research: sources/bpf-next/fs/ocfs2/export.c

Source group: `group-003643-4aa65ffcfd6e`
Grouped report: `Docs/researches/groups/group-003643-4aa65ffcfd6e_research.md`

## `sources/bpf-next/fs/ocfs2/export.c`
- Purpose: NFS/exportfs integration for OCFS2, mapping between file handles and dentries/parents.
- Important symbols/configuration: `struct ocfs2_inode_handle` stores `(blkno, generation)`; `ocfs2_encode_fh()` emits either 3-word self handles or 6-word self+parent handles; `ocfs2_export_ops` binds `encode_fh`, `fh_to_dentry`, `fh_to_parent`, and `get_parent`.
- Dependencies: uses `ocfs2_nfs_sync_lock()` to synchronize against cluster-wide inode deletion, `ocfs2_test_inode_bit()` to verify allocator ownership, `ocfs2_iget()/ocfs2_ilookup()` for inode materialization, `ocfs2_inode_lock()` for parent lookup, and exportfs/VFS helpers like `d_obtain_alias()`.
- Integration role: this is the bridge that lets NFS reconstruct stable dentries from OCFS2’s on-disk inode identity while defending against stale file handles caused by clustered delete/reuse.
- Risks and study notes: stale-handle prevention depends on both allocator-bit checks and generation validation. The EX `nfs_sync` lock is a notable serialization point; understanding when it is required versus when in-memory inode lookup suffices is key for tracing export correctness and cluster delete races.
