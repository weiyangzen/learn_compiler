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

## `sources/bpf-next/fs/ceph/cache.h`
Compile-time fscache abstraction for Ceph.

- Purpose: declare the fscache wrapper API and provide `CONFIG_CEPH_FSCACHE` / no-fscache variants.
- Important symbols:
  - Cookie access and lifecycle: `ceph_fscache_cookie`, `ceph_fscache_register_fs`, `ceph_fscache_register_inode_cookie`, `ceph_fscache_unregister_*`.
  - Data-path helpers: `ceph_fscache_resize`, `ceph_fscache_unpin_writeback`, `ceph_fscache_dirty_folio`, `ceph_is_cache_enabled`.
- Dependencies visible here: `linux/netfs.h`, optional `linux/fscache.h`, `netfs_i_cookie`, `netfs_unpin_writeback`.
- Integration role: lets the rest of Ceph code call a stable API regardless of whether fscache support is compiled in. In the disabled case, dirtying falls back from `netfs_dirty_folio` to `filemap_dirty_folio`.
- Risks / tricky points:
  - Behavior differs materially by config: cache-enabled builds pin/unpin writeback and report cache-enabled state from the cookie; disabled builds become no-ops.
  - `ceph_fscache_resize()` wraps `use_cookie`/`unuse_cookie`; callers rely on this for correct metadata update sequencing.
- Study notes: good file to read before `addr.c` because it clarifies which helpers are real operations and which collapse to no-ops when caching is disabled.

## `sources/bpf-next/fs/ceph/caps.c`
Ceph capability engine: capability allocation, tracking, flushing, revocation, import/export, waiting, and fsync/writeback coordination.

- Purpose: manages the client-side state machine for MDS-issued caps that authorize cached metadata/data access and async metadata flushes.
- Important symbols:
  - Debug/representation: `ceph_cap_string`, `gcap_string`.
  - Cap pool management: `ceph_caps_init`, `ceph_caps_finalize`, `ceph_reserve_caps`, `ceph_get_cap`, `ceph_put_cap`.
  - Per-inode cap tree/state: `__get_cap_for_mds`, `ceph_add_cap`, `__ceph_remove_cap`, `ceph_remove_cap`.
  - Issued/wanted/used logic: `__ceph_caps_issued`, `__ceph_caps_used`, `__ceph_caps_file_wanted`, `__ceph_caps_wanted`, `__ceph_caps_mds_wanted`.
  - Dirty/flush pipeline: `__ceph_mark_dirty_caps`, `__mark_caps_flushing`, `__prep_cap`, `encode_cap_msg`, `__send_cap`, `ceph_check_caps`, `try_flush_caps`.
  - Snapshot-cap flushing: `__ceph_flush_snaps`, `ceph_flush_snaps`, `__send_flush_snap`, `ceph_remove_capsnap`.
  - Cap acquisition/release for callers: `ceph_try_get_caps`, `__ceph_get_caps`, `ceph_get_caps`, `ceph_put_cap_refs`, `ceph_put_wrbuffer_cap_refs`.
  - Message handlers: `ceph_handle_caps`, `handle_cap_grant`, `handle_cap_flush_ack`, `handle_cap_flushsnap_ack`, `handle_cap_trunc`, `handle_cap_export`, `handle_cap_import`.
  - User-visible sync paths: `ceph_fsync`, `ceph_write_inode`.
- Dependencies visible here: MDS sessions and messages, snap realms, fscrypt fields inside cap messages, pagecache invalidation/fscache invalidation, writeback, unsafe request tracking, delayed work queues, inode dirtying and iversion.
- Integration role: this file is the control plane behind almost every data-path decision in `addr.c`. Data I/O and mmap consume caps/refcounts; this file decides when those caps exist, when they must be flushed, when revokes block callers, and how snapshot metadata is serialized back to the MDS.
- Risks / tricky points:
  - Heavy concurrency: `i_ceph_lock`, multiple MDS session locks, `snap_rwsem`, dirty/flushing lists, wait queues, and delayed work all interact.
  - Two related but distinct cap states matter everywhere: `issued` (what MDS currently allows) vs `implemented` (including not-yet-acknowledged revocations). Many correctness checks depend on the difference.
  - Flush ordering is strict. `flush_tid`, `oldest_flush_tid`, and the cap-flush lists ensure metadata/snapshot flushes are acked in order and that waiters do not observe false completion.
  - Revocation can trigger page invalidation, queued writeback, wakeups, or forced cap release messages depending on dirty/cache state.
  - Message versioning matters: `encode_cap_msg()` writes version 12 and conditionally embeds fscrypt metadata; `ceph_handle_caps()` decodes fields progressively by version.
- Study notes:
  - `ceph_check_caps()` is the central decision function; most higher-level behavior reduces to what it decides to retain, flush, revoke-ack, or request.
  - `try_get_cap_refs()` and `__ceph_get_caps()` explain why writers may wait on cap snaps, max-size growth, stale sessions, or file-lock error state.
  - Snapshot handling is split: dirty page snapshot contexts live in `addr.c`, but snapshot metadata flush and ack lifecycle live here.
  - Fsync semantics are hybrid: file data goes through writeback first, then metadata caps are flushed and unsafe MDS requests are waited out.

## `sources/bpf-next/fs/ceph/ceph_frag.c`
Minimal helper for Ceph fragment ordering.

- Purpose: compare two encoded Ceph fragment identifiers by logical value, then by bit width.
- Important symbol: `ceph_frag_compare(__u32 a, __u32 b)`.
- Dependencies visible here: `ceph_frag_value()` and `ceph_frag_bits()` from Ceph types headers.
- Integration role: utility comparator for code that stores or sorts Ceph fragment IDs.
- Risks / tricky points: none visible beyond relying on the fragment encoding helpers to be stable and consistent.
- Study notes: the comparison rule is explicit and simple: value first, specificity second.

## `sources/bpf-next/fs/ceph/crypto.c`
Ceph’s fscrypt integration layer for inode contexts, encrypted filenames, and page/block encryption helpers.

- Purpose: bridges Linux fscrypt APIs with Ceph-specific wire formats and naming rules, including snapshot-name special handling.
- Important symbols:
  - Fscrypt ops/context: `ceph_crypt_get_context`, `ceph_crypt_set_context`, `ceph_fscrypt_ops`, `ceph_fscrypt_set_ops`, `ceph_fscrypt_prepare_context`, `ceph_fscrypt_as_ctx_to_req`.
  - Encrypted names: `parse_longname`, `ceph_encode_encrypted_dname`, `ceph_fname_to_usr`, `ceph_fscrypt_prepare_readdir`.
  - Data encryption helpers: `ceph_fscrypt_decrypt_block_inplace`, `ceph_fscrypt_encrypt_block_inplace`, `ceph_fscrypt_decrypt_pages`, `ceph_fscrypt_decrypt_extents`, `ceph_fscrypt_encrypt_pages`.
- Dependencies visible here: Linux `fscrypt` APIs, base64 helpers, SHA-256, Ceph inode/fs structures, snapshot dir naming conventions, `__ceph_setattr`.
- Integration role: used by both metadata and data paths. `addr.c` calls the page/extents helpers for encrypted read/write I/O; dentry/caps code uses encrypted-name handling and fscrypt-auth fields.
- Risks / tricky points:
  - Snapshot directory names beginning with `_` use a Ceph-specific synthetic format `_<SNAPNAME>_<INO>` and require inode lookup/parsing before encrypt/decrypt.
  - Long encrypted names are truncated by hashing the ciphertext tail before base64 encoding; callers need the full ciphertext elsewhere if exact round-tripping is required.
  - Context setters copy fscrypt auth into Ceph-specific structures and persist it via setattr; length/version mismatches return buffer/format errors.
  - Page crypto helpers only operate on full crypto blocks; partial-tail behavior is intentionally ignored/masked.
- Study notes:
  - `ceph_fname_to_usr()` is the clearest read-side path: choose snapshot inode if needed, ensure readdir crypto state, optionally keep raw MDS name on nokey, else base64-decode and hand to fscrypt.
  - `ceph_fscrypt_prepare_readdir()` can mark a directory non-complete if a key becomes available during readdir prep, which directly affects directory cache validity.

## `sources/bpf-next/fs/ceph/crypto.h`
Public declarations and config-gated inline helpers for Ceph fscrypt support.

- Purpose: defines Ceph fscrypt constants, auth/header structures, filename conversion interface, page helpers, and no-op fallbacks when `CONFIG_FS_ENCRYPTION` is disabled.
- Important symbols/configuration:
  - Block geometry: `CEPH_FSCRYPT_BLOCK_SHIFT`, `CEPH_FSCRYPT_BLOCK_SIZE`, `CEPH_FSCRYPT_BLOCK_MASK`.
  - Wire structs: `struct ceph_fscrypt_truncate_size_header`, `struct ceph_fscrypt_auth`, `ceph_fscrypt_auth_len()`.
  - Filename buffer helpers: `ceph_fname_alloc_buffer`, `ceph_fname_free_buffer`, `ceph_encode_encrypted_dname`, `ceph_fname_to_usr`.
  - Range helpers: `ceph_fscrypt_blocks()`, `ceph_fscrypt_adjust_off_and_len()`.
  - Page helpers: decrypt/encrypt APIs plus `ceph_fscrypt_pagecache_page()` and `ceph_fscrypt_page_offset()`.
  - Name-length policy: `CEPH_NOHASH_NAME_MAX`.
- Dependencies visible here: `sha2`, `fscrypt`, `base64`, `struct ceph_sparse_extent`.
- Integration role: shared contract between metadata code, address-space I/O, and any caller that must adapt offsets or names for encrypted Ceph files.
- Risks / tricky points:
  - The header explicitly encodes the rule that wire I/O on encrypted files must be rounded to whole crypto blocks.
  - Behavior changes substantially by config: with fscrypt disabled, most helpers become pass-throughs or no-ops, and encrypted-parent creation is rejected with `-EOPNOTSUPP`.
  - `CEPH_NOHASH_NAME_MAX` is tuned around Ceph snapshot-name constraints and base64 expansion, so changing it affects ABI-visible filename formatting.
- Study notes: read this before `crypto.c` and the fscrypt branches in `addr.c`; it defines the block-alignment invariants that those implementations rely on.
