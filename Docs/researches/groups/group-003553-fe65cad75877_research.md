## `sources/bpf-next/fs/ceph/debugfs.c`
Purpose: debugfs surface for CephFS client state under `CONFIG_DEBUG_FS`, exposing MDS map/session state, outstanding metadata requests, caps, client metrics, negotiated feature bits, and subvolume metrics.

Important symbols/configuration:
- `ceph_session_feature_table`: maps `CEPHFS_FEATURE_*` bits to readable names for `metric_features_show()`.
- `*_show()` seq-file producers:
  - `mdsmap_show()`: dumps epoch/root/max MDS/session timing and per-rank address/state.
  - `mdsc_show()`: iterates `mdsc->request_tree` and prints outstanding MDS requests, including paths/dentries.
  - `metrics_file_show()`, `metrics_latency_show()`, `metrics_size_show()`, `metrics_caps_show()`: expose inode/cap counters and aggregated latency/size stats from `struct ceph_client_metric`.
  - `caps_show()`: reservation state, per-inode caps via `ceph_iterate_session_caps()`, and cap waiters.
  - `mds_sessions_show()`, `status_show()`: client identity/session states/blocklist status.
  - `subvolume_metrics_show()`: last-sent snapshot, send counters, and pending unsent metrics.
  - `metric_features_show()`: reports whether metrics/subvolume metrics are effectively enabled based on `disable_send_metrics`, active metric session, and negotiated feature bits.
- `DEFINE_SHOW_ATTRIBUTE(...)` wires seq producers into file operations.
- `congestion_kb_get/set` and `congestion_kb_fops`: mutable mount tuning knob via debugfs.
- `ceph_fs_debugfs_init()`/`ceph_fs_debugfs_cleanup()`: create/remove files and the `metrics/` directory; no-op stubs when debugfs is disabled.

Dependencies:
- VFS/debugfs/seq_file helpers.
- Ceph client structures from `super.h`, `mds_client.h`, `metric.h`, `subvolume_metrics.h`.
- Feature/session/cap helpers such as `ceph_mds_state_name`, `ceph_cap_string`, `ceph_subvolume_metrics_dump`.

Integration role:
- Observability-only module for live kernel/client debugging.
- Bridges runtime MDS session state and per-client metrics to userspace inspection without affecting protocol behavior, except `writeback_congestion_kb` being writable.

Risks:
- Heavy debug reads can walk large trees/lists and take `mdsc->mutex`, session mutexes, spinlocks, and copy metric snapshots; low functional risk but possible diagnostic overhead.
- `metric_features_show()` snapshots `session_features` under `mdsc->mutex` then evaluates bits after unlock; suitable for debug output, not strict synchronization.
- `congestion_kb_set()` trusts `u64 -> int` narrowing.

Study notes:
- Good entry point for understanding which CephFS client internals are considered operationally important.
- Subvolume metric support is explicitly feature-gated by both mount/module state and negotiated MDS session bits.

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

## `sources/bpf-next/fs/ceph/export.c`
Purpose: NFS/exportfs support for CephFS, including encoding file handles and resolving them back to dentries/parents/names, with explicit handling for snapshots and snapdirs.

Important symbols/configuration:
- File-handle layouts:
  - `struct ceph_nfs_fh`: inode only.
  - `struct ceph_nfs_confh`: inode + parent inode.
  - `struct ceph_nfs_snapfh`: inode + snapid + parent inode + dentry hash.
  - Corresponding `CEPH_FH_*_SIZE` macros.
- Encoding:
  - `ceph_encode_fh()` chooses basic vs parent-aware handles; snapshots delegate to `ceph_encode_snapfh()`.
  - `ceph_encode_snapfh()` stores enough information to resolve snapped dentries, including parent and name hash when available.
- Inode/dentry lookup:
  - `__lookup_inode()` issues `CEPH_MDS_OP_LOOKUPINO` if inode not cached.
  - `ceph_lookup_inode()` rejects unlinked inodes (`i_nlink == 0`).
  - `__fh_to_dentry()` validates link state using `CEPH_CAP_LINK_SHARED`.
  - `__snapfh_to_dentry()` resolves snapshot/snapdir handles, including snapped-parent cases.
- Parent resolution:
  - `__get_parent()` uses `CEPH_MDS_OP_LOOKUPPARENT`.
  - `ceph_get_parent()` special-cases snapped directories and snapdirs.
  - `ceph_fh_to_parent()` falls back from lookup-parent to direct parent inode handle resolution.
- Name resolution:
  - `__get_snap_name()` walks snapshot directory entries via repeated `CEPH_MDS_OP_LSSNAP`.
  - `ceph_get_name()` uses `CEPH_MDS_OP_LOOKUPNAME`, plus fscrypt name translation when directory is encrypted.
- Export hooks: `ceph_export_ops`.

Dependencies:
- exportfs API (`struct export_operations`).
- Ceph MDS lookup operations and reply parsing.
- Dcache alias lookup, link-count semantics, fscrypt filename translation.

Integration role:
- Lets CephFS participate in NFS/exported filesystem workflows where stable-ish file handles and parent/name reconstruction are required.
- Snapshot support is first-class and more complex than normal inode export because path identity depends on snap context and sometimes parent/name hash.

Risks:
- Handle formats are compact and inode-number-centric; correctness depends on server support for `LOOKUPINO`/snapped inode lookup and on preserved parent/hash hints.
- `__snapfh_to_dentry()` explicitly reports `-EOPNOTSUPP` if MDS cannot resolve snapped inode lookup.
- Name reconstruction for snapshots may require iterative snapshot listing and can be expensive.

Study notes:
- The choice of `FILEID_BTRFS_WITH_PARENT` for snapshot handles is notable: exportfs type reuse, not Btrfs semantics.
- Snapshot parent resolution deliberately prefers “snapdir of head inode” simplification over full path fidelity.

## `sources/bpf-next/fs/ceph/file.c`
Purpose: CephFS regular-file operations: open/release, buffered/direct/synchronous I/O, async OSD completion handling, fallocate hole punching, and copy-offload via OSD `copy-from`.

Important symbols/configuration:
- Metrics/subvolume accounting:
  - `ceph_record_subvolume_io()` records per-subvolume I/O latencies/bytes.
  - Read/write/copy paths update `struct ceph_client_metric`.
- Open/init:
  - `ceph_flags_sys2wire()` maps Linux open flags to Ceph wire flags.
  - `prepare_open_request()` prepares `OPEN`/`CREATE` MDS requests.
  - `ceph_init_file_info()` / `ceph_init_file()` allocate per-file/per-dir state and manage fmode refs.
  - `ceph_renew_caps()` reacquires caps after session loss.
  - `ceph_open()` fast-paths when existing caps suffice, otherwise sends MDS open.
- Async create:
  - `try_prep_async_create()` requires delegated inode numbers, cached layout, correct caps, and complete/leased dentry state.
  - `restore_deleg_ino()`, `wake_async_create_waiters()`.
  - `ceph_async_create_cb()` handles async MDS completion.
  - `ceph_finish_async_create()` synthesizes local inode state before server completion fully lands.
  - `ceph_atomic_open()` combines lookup/create/open and optionally uses async create.
- Read paths:
  - `__ceph_sync_read()` / `ceph_sync_read()` perform synchronous OSD reads, sparse-read handling, decryption, hole zeroing, EOF retry bookkeeping.
  - `ceph_read_iter()` chooses buffered cache read vs sync/direct path based on caps, flags, inline data, and retries.
  - `ceph_splice_read()` mirrors buffered-read cap logic for splice.
- Write paths:
  - `ceph_direct_read_write()` handles direct I/O with bvec pinning, optional async completion, OSD request splitting, sparse reads for direct read.
  - `ceph_sync_write()` performs synchronous writes, including fscrypt read-modify-write on partial crypto blocks and assert-version retry.
  - `ceph_write_iter()` arbitrates buffered vs sync/direct writes, snap-context retries on `-EOLDSNAPC`, dirty-cap marking, and sync behavior near full pools.
- Async OSD I/O:
  - `struct ceph_aio_request`, `struct ceph_aio_work`.
  - `ceph_aio_complete_req()`, `ceph_aio_complete()`, `ceph_aio_retry_work()` manage multi-request completion and old-snap-context retries.
- Other operations:
  - `ceph_release()`, `ceph_llseek()`.
  - Hole punch: `ceph_zero_partial_page()`, `ceph_zero_pagecache_range()`, `ceph_zero_partial_object()`, `ceph_zero_objects()`, `ceph_fallocate()`.
  - Copy offload: `get_rd_wr_caps()`, `is_file_size_ok()`, `ceph_alloc_copyfrom_request()`, `ceph_do_objects_copy()`, `__ceph_copy_file_range()`, `ceph_copy_file_range()`.
  - Ops table: `ceph_file_fops`.

Dependencies:
- Ceph MDS caps/open/create protocol.
- Ceph OSD request machinery, file layout/object mapping, snap contexts.
- Fscrypt block alignment and encryption/decryption helpers.
- Linux page cache, direct I/O, splice, inode versioning, writeback, fallocate, and VFS copy-range plumbing.

Integration role:
- Main CephFS data plane between VFS syscalls and OSD object I/O.
- Uses MDS-issued caps to decide when local buffered I/O is coherent versus when synchronous/direct OSD paths are required.
- Connects data I/O accounting to both generic client metrics and CephFS subvolume metrics.

Risks:
- Multiple I/O modes mean many correctness boundaries: buffered vs sync/direct, snap-context retries, inline-data fallback, sparse reads, and fscrypt alignment.
- Async create locally fabricates inode state before final callback; failure handling must shut down or wake waiters correctly.
- Direct I/O async completion spans pinned user pages/bvec lifetime and delayed error propagation.
- Copy offload is intentionally narrow: same cluster, compatible layout, no encryption, full-object aligned copies; otherwise it falls back.

Study notes:
- The cap model is central: most read/write mode choices are driven by what caps are currently held.
- Fscrypt support materially changes both read and write paths, especially partial-block writes.
- `copy_file_range` optimization is object-level, not generic byte-range cloning; layout constraints are explicit and strict.
