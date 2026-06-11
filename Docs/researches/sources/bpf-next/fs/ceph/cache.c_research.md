# Research: sources/bpf-next/fs/ceph/cache.c

Source group: `group-003552-1ad1ace92d91`
Grouped report: `Docs/researches/groups/group-003552-1ad1ace92d91_research.md`

## `sources/bpf-next/fs/ceph/cache.c`
Thin fscache integration layer for Ceph.

- Purpose: register filesystem/inode cache cookies and provide small wrappers for cookie use, update, invalidate, and teardown.
- Important symbols: `ceph_fscache_register_fs`, `ceph_fscache_unregister_fs`, `ceph_fscache_register_inode_cookie`, `ceph_fscache_unregister_inode_cookie`, `ceph_fscache_use_cookie`, `ceph_fscache_unuse_cookie`, `ceph_fscache_update`, `ceph_fscache_invalidate`.
- Dependencies visible here: `fscache_*` APIs, `ceph_inode_info`, `ceph_fs_client`, mount option `fscache_uniq`, inode state `I_NEW`.
- Integration role: provides the backing cache object identity. Filesystem registration creates a volume name from FSID plus optional mount-specific suffix; inode registration binds regular-file inodes to cookies and marks mappings with `mapping_set_release_always`.
- Risks / tricky points:
  - Cookie registration is restricted to new regular-file inodes; calling it on reused/non-new inodes would violate assumptions.
  - Volume acquisition failure is surfaced through `errorfc()` and disables caching by nulling `fsc->fscache`.
  - Update/unuse paths depend on `ci->i_version` and current `i_size`; stale metadata here would desynchronize the cache.
- Study notes: this file is intentionally small; most interesting behavior lives in `addr.c`, which calls these wrappers during folio dirtying, read/write completion, invalidation, and writeback.
