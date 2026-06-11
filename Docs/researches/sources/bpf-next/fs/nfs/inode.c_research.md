# Research: sources/bpf-next/fs/nfs/inode.c

Source group: `group-003610-e19837409175`
Grouped report: `Docs/researches/groups/group-003610-e19837409175_research.md`

## `sources/bpf-next/fs/nfs/inode.c`
- Purpose: core NFS inode lifecycle, attribute-cache coherency, inode lookup/instantiation from filehandles, open-context management, fscache integration, per-net initialization, and module init/exit.
- Important symbols:
  `nfs_fhget` is the central inode constructor/lookup path; it initializes inode ops/aops based on file type, copies filehandle metadata, seeds cache-validity bits, and calls `nfs_fscache_init_inode`.
  `__nfs_revalidate_inode`, `nfs_refresh_inode`, `nfs_update_inode`, and `nfs_check_inode_attributes` implement attribute revalidation and coherency.
  `nfs_set_cache_invalid`, `nfs_clear_invalid_mapping`, `nfs_revalidate_mapping` manage local invalidation and page-cache teardown with explicit synchronization around `NFS_INO_INVALIDATING`.
  `nfs_setattr` and `nfs_setattr_update_inode` implement setattr writeback/revalidation flow.
  open-context and lock-context lifetime is handled by `alloc_nfs_open_context`, `nfs_inode_attach_open_context`, `nfs_get_lock_context`, `put_nfs_open_context`, and related helpers.
  module startup/teardown lives in `init_nfs_fs` / `exit_nfs_fs`.
- Dependencies/configuration:
  heavily coupled to NFSv4 delegation/pNFS, FS-Cache hooks, RPC ops, sysfs/proc setup, per-net registration, and optional security label/xattr support.
  `enable_ino64` is a module parameter controlling user-visible inode-number truncation behavior.
- Integration role: this is the central state-management file for the NFS client. Mount, lookup, getattr, setattr, cache invalidation, pagecache, delegations, and optional fscache all intersect here.
- Risks:
  attribute ordering is tricky: the code uses generation counters plus NFSv4 change-attribute semantics to reject stale RPC replies and track out-of-order gaps via `nfsi->ooo`.
  invalidation synchronization is subtle; `nfs_clear_invalid_mapping` relies on bit waits and acquire/release ordering around `cache_validity`.
  delegated attributes suppress invalidation/update of selected fields; correctness depends on those delegation checks being exact.
  `nfs_update_inode` has many partial-update paths where unsupported attrs preserve invalid bits rather than overwriting cached data.
- Study notes: the best way to understand coherence is to trace three loops:
  `nfs_fhget` for initial inode materialization,
  `nfs_getattr` -> `__nfs_revalidate_inode` -> `nfs_refresh_inode` for read-side validation,
  `nfs_setattr` / write completion -> `nfs_post_op_update_inode*` -> `nfs_update_inode` for write-side update.
