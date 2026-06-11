# Research: sources/bpf-next/fs/nfs/dir.c

Source group: `group-003609-b6f73367f036`
Grouped report: `Docs/researches/groups/group-003609-b6f73367f036_research.md`

## `sources/bpf-next/fs/nfs/dir.c`
- Purpose: core NFS directory/VFS implementation. It wires directory `file_operations`, maintains readdir cache state, handles lookup/revalidation/open/create/remove/rename/symlink/link, and implements an inode-scoped access-permission cache.
- Important symbols: `nfs_dir_operations`, `nfs_dir_aops`, `nfs_opendir()/nfs_closedir()/nfs_readdir()`, `struct nfs_open_dir_context`, `struct nfs_cache_array`, `nfs_lookup_revalidate*()`, `nfs_lookup()`, `nfs_atomic_open*()`, `nfs_unlink()/nfs_rename()`, `nfs_access_*()`.
- Readdir design: directory entries are cached in folios as `nfs_cache_array` objects keyed by hashed cookies (`nfs_readdir_folio_cookie_hash`). It fills from RPC/XDR (`nfs_readdir_xdr_filler()`, `nfs_readdir_folio_filler()`), validates by change attribute, and falls back to `uncached_readdir()` when cookies disappear or page-cache search fails.
- Lookup/revalidation design: dentries carry a directory verifier in `dentry->d_time`; revalidation compares it against the parent change attribute and may force on-the-wire lookup/inode revalidation. There is special handling for delegations, case-insensitive servers, negative dentries, RCU walk, and blocked dentries during unlink/rename.
- Mutation paths: `nfs_do_create`, `nfs_mknod`, `nfs_mkdir`, `nfs_rmdir`, `nfs_unlink`, `nfs_symlink`, `nfs_link`, `nfs_rename` all coordinate VFS dcache state with RPC results. `block_revalidate()/unblock_revalidate()` temporarily gate lookup during destructive ops; sillyrename is used for busy unlinks/rename targets.
- Access cache: per-inode RB-tree + LRU keyed by `cred`/groups, with shrinker support and tunable `nfs_access_max_cachesize`. `nfs_do_access()` prefers cached access bits, falls back to server `ACCESS`, then maps NFS access masks to Linux `MAY_*`.
- Dependencies/integration: heavy use of `NFS_PROTO(...)` RPC ops, VFS dentry/inode APIs, page cache/folio APIs, XDR decode helpers, delegation helpers, tracepoints, and pNFS-aware commit/info invalidation helpers.
- Risks/study notes: this file mixes several subsystems, so lock/RCU ordering matters. Readdir correctness depends on cookie ordering/verifier handling; cache hash collisions are tolerated by validation/reinit but can cause churn. Good study slices are: `nfs_readdir()` state machine, `nfs_do_lookup_revalidate()`, and the unlink/rename blocking protocol around `d_fsdata`.
