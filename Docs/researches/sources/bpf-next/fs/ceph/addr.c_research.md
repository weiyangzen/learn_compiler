# Research: sources/bpf-next/fs/ceph/addr.c

Source group: `group-003552-1ad1ace92d91`
Grouped report: `Docs/researches/groups/group-003552-1ad1ace92d91_research.md`

## `sources/bpf-next/fs/ceph/addr.c`
Ceph’s page-cache / `netfs` / mmap I/O implementation. This file ties VFS address-space operations to Ceph MDS caps, OSD object I/O, snapshot contexts, fscrypt, and optional fscache.

- Purpose: implements buffered read/write, readahead shaping, writeback, mmap fault/page-mkwrite, inline-data fallback, and a pool-permission probe/cache.
- Core state model: every dirty folio stores a `struct ceph_snap_context *` in `folio->private`; inode-side counters (`i_wrbuffer_ref`, `i_wrbuffer_ref_head`, per-`ceph_cap_snap::dirty_pages`) preserve snapshot-ordered dirty accounting.
- Important symbols:
  - Read path: `ceph_netfs_expand_readahead`, `ceph_netfs_prepare_read`, `ceph_netfs_issue_read`, `finish_netfs_read`, `ceph_init_request`, `ceph_netfs_free_request`, `ceph_netfs_ops`.
  - Dirtying/invalidation: `ceph_dirty_folio`, `ceph_invalidate_folio`, `page_snap_context`.
  - Buffered writeback: `struct ceph_writeback_ctl`, `get_oldest_context`, `write_folio_nounlock`, `writepages_finish`, `ceph_writepages_start`, `ceph_submit_write`.
  - Write serialization: `ceph_find_incompatible`, `ceph_netfs_check_write_begin`, `ceph_write_begin`, `ceph_write_end`.
  - mmap: `ceph_filemap_fault`, `ceph_page_mkwrite`, `ceph_vmops`, `ceph_mmap_prepare`.
  - Inline data / pool permissions: `ceph_fill_inline_data`, `ceph_uninline_data`, `__ceph_pool_perm_get`, `ceph_pool_perm_check`.
- Dependencies visible here: `netfs`, pagecache/folio APIs, Ceph OSD requests, MDS cap helpers, fscrypt helpers from `crypto.h`, optional fscache hooks from `cache.h`, metrics/subvolume metrics, stripe/object mapping helpers.
- Integration role: this is the main translation layer between Linux cache semantics and Ceph’s object/snapshot/capability model. Reads/writes are constrained by stripe geometry and snapshot order; mmap write faults also route through the same snapshot compatibility logic.
- Risks / tricky points:
  - Snapshot ordering is strict: writeback must process only the oldest dirty `snapc`; getting refcount or `folio->private` lifetime wrong would corrupt ordering/accounting.
  - Several fscrypt paths rely on rounded offsets/lengths and bounce pages; comments mark current limitations/TODOs around `iov_iter` and aligned lengths.
  - Mixed synchronous (`write_folio_nounlock`) and async (`writepages_finish`) writeback paths both manipulate cap refs, dirty counters, congestion thresholds, and writeback bits; these lifetimes are easy to break.
  - Forced-unmount/shutdown paths deliberately convert many flows to `-EIO`/`-ESTALE`; error propagation is intentional and spread across read, write, mmap, and permission-probe paths.
  - Pool permission caching uses an rb-tree keyed by pool + namespace and actively probes read/write ability with OSD `STAT`/`CREATE`; failures other than permission are treated as operational errors.
- Study notes:
  - The opening comment explains the central invariant: dirty folios are tagged with snapshot context, and writeback proceeds in snap order.
  - `ceph_writepages_start` is the large batching engine: tagged folio scan, lock/clear dirty, coalesce contiguous ranges, emit one or more OSD write extents, then loop/restart when needed.
  - Inline data is treated as a special read/mmap fallback (`GETATTR` + copy into iterator/pagecache) and can later be “uninlined” into OSD objects with guarded xattr version updates.
  - `ceph_aops` is the compact summary of what this file exports to the VFS.
