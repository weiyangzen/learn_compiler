# Research: sources/bpf-next/fs/ceph/inode.c

Source group: `group-003554-2658e4007fdb`
Grouped report: `Docs/researches/groups/group-003554-2658e4007fdb_research.md`

## `sources/bpf-next/fs/ceph/inode.c`
- Purpose: core CephFS inode implementation. It owns inode allocation/eviction, inode lookup and hashing, MDS metadata assimilation, frag-tree maintenance, dentry/lease cache updates, readdir prepopulation, async inode work, and the main `getattr`/`setattr` path.
- Important symbols:
  - Inode lifecycle: `ceph_alloc_inode`, `ceph_free_inode`, `ceph_evict_inode`, `ceph_new_inode`, `ceph_get_inode`, `ceph_get_snapdir`.
  - Metadata hydration: `ceph_fill_inode`, `ceph_fill_trace`, `ceph_fill_file_size`, `ceph_fill_file_time`, `ceph_inode_set_subvolume`.
  - Dir fragmentation: `__get_or_create_frag`, `__ceph_find_frag`, `ceph_choose_frag`, `ceph_fill_dirfrag`, `ceph_fill_fragtree`.
  - Readdir cache path: `ceph_readdir_prepopulate`, `fill_readdir_cache`, `ceph_readdir_cache_release`.
  - Background work and truncation: `ceph_queue_inode_work`, `ceph_inode_work`, `ceph_do_invalidate_pages`, `__ceph_do_pending_vmtruncate`.
  - Attribute ops: `__ceph_setattr`, `ceph_setattr`, `__ceph_do_getattr`, `ceph_getattr`, `ceph_permission`, `ceph_do_getvxattr`.
- Configuration and protocol-relevant behavior:
  - `CONFIG_FS_ENCRYPTION` gates fscrypt auth blobs, encrypted symlink handling, and encrypted truncate RMW via `fill_fscrypt_truncate`.
  - Capability bits (`CEPH_CAP_*`) drive whether updates are applied locally or must go to MDS; `ceph_try_to_choose_auth_mds` biases metadata reads toward the auth MDS for some lock/xattr/rstat cases.
  - Snapshots are special-cased throughout (`CEPH_NOSNAP`, `CEPH_SNAPDIR`), including snapdir inode synthesis and device reporting in `ceph_getattr`.
- Dependencies:
  - Heavy VFS integration: `inode`, `dentry`, page cache, `i_rwsem`, ACL/xattr helpers, `generic_fillattr`, `setattr_prepare`, `generic_permission`.
  - Ceph MDS client/reply machinery from `super.h`, `mds_client.h`, `cache.h`, `crypto.h`, plus netfs/fscache helpers and fscrypt.
  - Uses rbtrees for dir frag state and cap/xattr indexing; workqueues for deferred writeback/invalidate/truncate.
- Integration role:
  - This is the glue between remote MDS state and local VFS objects. `ceph_fill_inode` and `ceph_fill_trace` are the main reply-consumption entry points; they populate mode/size/timestamps/layout/xattrs/caps and wire dentries to inodes. `ceph_readdir_prepopulate` extends that into speculative cache warming for directory scans.
- Risks:
  - Concurrency is dense: `i_ceph_lock`, `i_fragtree_mutex`, `i_truncate_mutex`, `snap_rwsem`, `d_lock`, and workqueue ordering all interact; correctness depends on capability state and version sequencing.
  - `decode_encrypted_symlink` writes `sym[declen + 1] = '\0'` after allocating `enclen + 1`, which is worth auditing for an off-by-one bug.
  - Several paths intentionally tolerate stale racing metadata and fall back to warnings or retries (`WARN_ONCE` on reply-dir mismatch, `-EAGAIN` retry loop for encrypted truncate), so edge behavior is subtle.
- Study notes:
  - Read this around the capability model first: most branching depends on “what caps are issued locally vs remotely authoritative”.
  - Trace one request end-to-end through `ceph_fill_trace` and one mutation through `__ceph_setattr`; those two paths explain most cache coherency decisions.
