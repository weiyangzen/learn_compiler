# Research: sources/bpf-next/fs/ceph/dir.c

Source group: `group-003553-fe65cad75877`
Grouped report: `Docs/researches/groups/group-003553-fe65cad75877_research.md`

## `sources/bpf-next/fs/ceph/dir.c`
Purpose: CephFS directory-side VFS implementation: readdir/seekdir, lookup/create/link/unlink/rename, dentry lease validation, dcache-backed directory iteration, and directory metadata reporting.

Important symbols/configuration:
- Readdir position encoding:
  - `ceph_make_fpos()`, `is_hash_order()`, `fpos_frag()`, `fpos_hash()`, `fpos_off()`, `fpos_cmp()`.
  - Encodes either hash-order or frag/name-order progress into `loff_t`.
- Dentry init/cache:
  - `ceph_d_init()` allocates `struct ceph_dentry_info`, initializes lease tracking, increments dentries metric.
  - `note_last_dentry()` stores resume state for incremental readdir.
- Dcache readdir path:
  - `__dcache_find_get_entry()` reads cached ordered dentries from `dir->i_data`.
  - `__dcache_readdir()` emits from cached dentries if directory is marked complete/ordered and lease generation matches.
  - Falls back to RPC readdir on `-EAGAIN`.
- RPC readdir path:
  - `ceph_readdir()` manages `"."`, `".."`, fscrypt preparation, frag selection, `CEPH_MDS_OP_READDIR` / `LSSNAP`, reply buffering, prepopulation/readdir-cache tracking, and final dir-complete marking.
  - `reset_readdir()`, `need_reset_readdir()`, `ceph_dir_llseek()` handle seek semantics and cached reply invalidation.
- Lookup/create/mutation:
  - `ceph_lookup()`, `ceph_finish_lookup()`, `ceph_handle_snapdir()`.
  - `ceph_mknod()`, `ceph_create()`, `ceph_symlink()`, `ceph_mkdir()`, `ceph_link()`, `ceph_unlink()`, `ceph_rename()`.
  - Async unlink path: `get_caps_for_async_unlink()`, `ceph_async_unlink_cb()`, `CEPH_MDS_R_ASYNC`.
- Dentry lease machinery:
  - `__ceph_dentry_lease_touch()`, `__ceph_dentry_dir_lease_touch()`, `__dentry_lease_unlist()`.
  - `__dentry_leases_walk()`, `ceph_trim_dentries()` prune expired dentry and dir leases.
  - `__dentry_lease_is_valid()`, `dentry_lease_is_valid()`, `__dir_lease_try_check()`, `dir_lease_is_valid()`.
  - `ceph_d_revalidate()`, `ceph_d_delete()`, `ceph_d_release()`, `ceph_d_prune()`.
- Misc:
  - `ceph_read_dir()` exposes directory stats when mounted with `DIRSTAT`.
  - `ceph_dentry_hash()` uses directory layout hash policy.
  - VFS ops tables: `ceph_dir_fops`, `ceph_snapdir_fops`, `ceph_dir_iops`, `ceph_snapdir_iops`, `ceph_dentry_ops`.

Dependencies:
- Ceph MDS request lifecycle (`ceph_mdsc_create_request`, `ceph_mdsc_do_request`, reply parsing).
- Capability/lease state in `ceph_inode_info` and `ceph_dentry_info`.
- Fscrypt helpers for encrypted lookup/readdir/symlink/link/rename paths.
- Kernel dcache, dir iteration, inode locking, page cache interfaces.

Integration role:
- Core metadata path between Linux VFS and Ceph MDS for directory operations.
- Implements Ceph-specific coherence optimization: complete-directory caching plus per-dentry and directory-wide leases/caps.
- Coordinates async directory mutations with local dcache/cap state.

Risks:
- Readdir correctness is delicate: state spans frag, hash-order, `last_name`, cache index, release/order counts, and fscrypt name handling.
- Async unlink assumes held caps plus primary-link constraints; failure path must repair local cache/error state.
- Lease trimming and revalidation rely on tight locking/RCU interactions; easy area for subtle stale-dentry bugs.
- `ceph_d_revalidate()` can fall back to synchronous lookup, so cache miss behavior is tied to MDS latency.

Study notes:
- Read `ceph_readdir()` together with lease/complete-dir helpers; they form the main client-side directory caching model.
- Async dir ops are capability-driven optimizations, not the default behavior.
- Snapdir handling is special-cased throughout lookup, mkdir/rmdir, and export-facing name resolution.
