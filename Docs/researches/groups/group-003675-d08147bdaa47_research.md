## `sources/bpf-next/fs/ubifs/compress.c`
Purpose: central UBIFS compression/decompression shim around the kernel async compression API. It normalizes buffer vs `folio` input/output, selects a compressor by UBIFS compression type, and falls back to raw copies when compression is disabled, ineffective, or fails.

Important symbols/configuration:
- `ubifs_compressors[]`: global compressor table indexed by `UBIFS_COMPR_*`.
- Static descriptors: `none_compr`, `lzo_compr`, `zlib_compr`, `zstd_compr`.
- `CONFIG_UBIFS_FS_LZO`, `CONFIG_UBIFS_FS_ZLIB`, `CONFIG_UBIFS_FS_ZSTD` decide whether `capi_name` is present and therefore whether the crypto API backend is actually allocatable.
- `ubifs_compress_common()` and `ubifs_decompress_common()` implement the real work for buffer and folio variants.
- `UBIFS_MIN_COMPR_LEN` and `UBIFS_MIN_COMPRESS_DIFF` gate whether compression is attempted and how much output shrinkage is required.

Dependencies/integration:
- Uses `crypto_alloc_acomp()`, `crypto_acomp_compress()`, `crypto_acomp_decompress()`, async request cloning, and folio-aware request setters from `<crypto/acompress.h>`.
- Uses highmem helpers `memcpy_from_folio()` / `memcpy_to_folio()`.
- Read path in `file.c` calls `ubifs_decompress_folio()` after optional decryption; write path elsewhere will feed compressed payloads into data nodes.

Risks:
- If a compression backend is not compiled in, decompression rejects the node with `-EINVAL`; on-disk data compressed with that type is unreadable in such a build.
- Compression silently degrades to `UBIFS_COMPR_NONE` on errors or poor compression ratio, so callers must honor the output `compr_type`.
- `ubifs_compress()`/`ubifs_compress_folio()` take `c` but do not use it here.

Study notes:
- The `-EAGAIN` path is important: stack request first, cloned request plus backlog/wait fallback second.
- `none_compr` is intentionally fake and never allocates a crypto transform.

## `sources/bpf-next/fs/ubifs/crypto.c`
Purpose: UBIFS glue to fscrypt. It exposes how UBIFS stores encryption context xattrs and how data nodes are encrypted/decrypted in place.

Important symbols/configuration:
- `ubifs_crypt_get_context()` / `ubifs_crypt_set_context()` map fscrypt context storage to UBIFS xattrs using `UBIFS_XATTR_NAME_ENCRYPTION_CONTEXT`.
- `ubifs_encrypt()` pads node payloads to `UBIFS_CIPHER_BLOCK_SIZE`, stores original compressed length in `dn->compr_size`, then encrypts in place.
- `ubifs_decrypt()` decrypts in place and restores logical compressed length from `compr_size`.
- `ubifs_crypt_operations` publishes the UBIFS fscrypt hooks, including `inode_info_offs` pointing at `struct ubifs_inode::i_crypt_info`.

Dependencies/integration:
- Depends on `ubifs_xattr_get/set()`, `ubifs_check_dir_empty()`, and fscrypt block helpers `fscrypt_encrypt_block_inplace()` / `fscrypt_decrypt_block_inplace()`.
- Integrates directly with `file.c`: read path decrypts before decompressing; write path must have compressed/plain payload ready before `ubifs_encrypt()`.

Risks:
- `compr_size` validation in `ubifs_decrypt()` is critical; bad values cause `-EINVAL` before decrypt output is trusted.
- Encryption works on the compressed payload length, not original file block length.
- Context creation is intentionally unlocked for new inodes; correctness relies on the inode still being unpublished.

Study notes:
- `out_len` in `ubifs_encrypt()` becomes padded cipher length; `out_len` in `ubifs_decrypt()` becomes restored compressed length.
- `legacy_key_prefix = "ubifs:"` matters for fscrypt key identification compatibility.

## `sources/bpf-next/fs/ubifs/debug.c`
Purpose: bulk of UBIFS debug infrastructure: human-readable dumps, structural consistency checks, fault injection/power-cut emulation, and debugfs controls.

Important symbols/configuration:
- Formatting/dump helpers: `dbg_snprintf_key()`, `dbg_ntype()`, `dbg_cstate()`, `dbg_jhead()`, `ubifs_dump_*()` family.
- Consistency checkers: `dbg_check_space_info()`, `dbg_check_synced_i_size()`, `dbg_check_dir()`, `dbg_check_tnc()`, `dbg_check_idx_size()`, `dbg_check_filesystem()`, ordering checks for scan lists.
- Index traversal: `dbg_walk_index()` loads znodes as needed and runs leaf/znode callbacks.
- Fault injection: `power_cut_emulated()`, `corrupt_data()`, and wrappers `dbg_leb_write/change/unmap/map()`.
- Debugfs plumbing: per-mount files under `ubi%d_%d`, plus global `/debugfs/ubifs/*` toggles.
- `ubifs_assert_failed()` implements assert policy via panic, R/O mode, or stack dump.

Dependencies/integration:
- Reaches across most UBIFS subsystems: TNC/index, lprops/LPT, budgeting, scan, journal, UBI I/O, VFS inode state, fscrypt names, debugfs, and random/time helpers.
- `debug.h` exposes the API and flag predicates; other files call checks like `dbg_check_synced_i_size()` and use `ubifs_assert()`.

Risks:
- Heavyweight checks (`dbg_check_filesystem()`, full index walks, LEB scans) are mount/runtime diagnostics, not cheap invariants.
- Fault injection intentionally corrupts buffers or returns `-EROFS`; callers must tolerate partially written media during tests.
- Several dump/check paths assume specific locks are or are not held; misuse can deadlock or produce misleading state.

Study notes:
- `dbg_check_filesystem()` builds an RB-tree of inferred inode metadata from leaves, then compares against inode nodes: useful for understanding UBIFS invariants.
- The debugfs boolean parser only accepts leading `'0'` or `'1'`.
- The saved-free-space logic temporarily zeroes `c->freeable_cnt` to avoid lazy-lprops skew.

## `sources/bpf-next/fs/ubifs/debug.h`
Purpose: public debug interface for UBIFS internals. It defines debug state structs, assertions, debug-print macros, feature toggles, and prototypes for dump/check/fault-injection/debugfs entry points.

Important symbols/configuration:
- Callback typedefs: `dbg_leaf_callback`, `dbg_znode_callback`.
- `struct ubifs_debug_info`: per-mount debug state including old root tracking, power-cut emulation state, saved budgeting/lprops snapshots, per-mount debugfs dentries, and bitfield toggles.
- `struct ubifs_global_debug_info`: global debug toggle bitfields.
- `ubifs_assert()` and `ubifs_assert_cmt_locked()` macros.
- Category-specific debug log macros such as `dbg_gen`, `dbg_tnc`, `dbg_budg`, `dbg_rcvry`.
- Inline predicates `dbg_is_chk_gen()`, `dbg_is_chk_index()`, `dbg_is_chk_fs()`, `dbg_is_tst_rcvry()`, etc., merging global and per-FS settings.

Dependencies/integration:
- Depends on UBIFS core types from `ubifs.h` and kernel debug primitives like `pr_debug`.
- Consumed across the filesystem for gated assertions/checks and for registration of debug lifecycle hooks.

Risks:
- `ubifs_assert()` is runtime-active and its behavior depends on `assert_action`; it is not a compile-time-only assertion.
- Debug flag accessors dereference `c->dbg`, so `ubifs_debugging_init()` must have run before use.

Study notes:
- `UBIFS_DFS_DIR_LEN` is hard-coded from formatted device/volume naming assumptions; it is defensive but easy to overlook.
- One declared symbol, `dbg_get_key_dump()`, is only a prototype in the visible subset; its implementation is elsewhere.

## `sources/bpf-next/fs/ubifs/dir.c`
Purpose: UBIFS directory/VFS operations: lookup, create, link/unlink, mkdir/rmdir, mknod, symlink, tmpfile, rename/exchange/whiteout, readdir, and directory-specific getattr/open/seek/release behavior.

Important symbols/configuration:
- `ubifs_new_inode()` allocates and initializes new UBIFS inodes, including fscrypt setup, inherited flags, orphan handling, and initial operation tables.
- `inherit_flags()` carries `UBIFS_COMPR_FL`, `UBIFS_SYNC_FL`, and directory-only `UBIFS_DIRSYNC_FL`.
- Lookup path: `ubifs_lookup()` plus `dbg_check_name()`, with fscrypt-aware hashed/name lookup variants.
- Mutation paths budget explicitly via `struct ubifs_budget_req` before journal updates.
- `ubifs_readdir()` implements cookie/hash-based directory iteration using `struct ubifs_dir_data`; offsets are hash-derived, not true linear positions.
- Rename logic is split across `do_rename()` and `ubifs_xrename()`, including `RENAME_WHITEOUT` support via `create_whiteout()`.

Dependencies/integration:
- Integrates with fscrypt filename setup/validation, inode creation, security xattr initialization, orphan handling, budgeting, and journal functions such as `ubifs_jnl_update()`, `ubifs_jnl_rename()`, `ubifs_jnl_xrename()`.
- Uses debug checks from `debug.c`/`debug.h`, especially `dbg_check_synced_i_size()`.
- Inode operation tables reference implementations in `file.c` and elsewhere (`ubifs_setattr`, `ubifs_fsync`, `ubifs_ioctl`, xattr ops).

Risks:
- The code deliberately permits unlink/rmdir to proceed even after `-ENOSPC` budgeting failure, relying on reserved deletion space; this is intentional but subtle.
- New non-xattr inodes start with `nlink = 0` and are orphaned until linked/journaled; crash consistency depends on correct orphan cleanup.
- `readdir()` cookies are hash-based and collision-prone by design; the file comment explicitly says this is not sufficient for NFS-style full seekdir/telldir semantics.
- Rename has many coupled size/nlink rollback paths; errors must restore directory sizes, nlinks, and whiteout state precisely.

Study notes:
- `ui_mutex` locking is the per-inode serialization layer UBIFS uses underneath VFS inode locking.
- Encryption context consistency is checked on lookup for encrypted dirs pointing to subdirs/symlinks.
- Directory size accounting is explicit and based on `CALC_DENT_SIZE(fname_len)` rather than generic VFS helpers.

## `sources/bpf-next/fs/ubifs/file.c`
Purpose: regular-file, device-node, symlink, mmap, read/writeback, truncate, setattr, fsync, and address-space operations. This is the core UBIFS file data path.

Important symbols/configuration:
- Read path: `read_block()`, `do_readpage()`, `ubifs_read_folio()`, plus optional sequential `ubifs_bulk_read()`.
- Compression/encryption ordering is explicit: lookup node -> optional `ubifs_decrypt()` -> `ubifs_decompress_folio()`.
- Write budgeting path: `ubifs_write_begin()`, `write_begin_slow()`, `allocate_budget()`, `ubifs_write_end()`, `cancel_budget()`.
- Dirty folio accounting relies on `folio->private` and `PG_checked` semantics described in the header comment.
- Writeback: `ubifs_writepage()` enforces the “don’t persist pages beyond last synced inode size” invariant, calling `write_inode()` before flushing such pages; `do_writepage()` sends data via `ubifs_jnl_write_data()`.
- Attribute/truncation path: `do_truncation()`, `do_setattr()`, `ubifs_setattr()`.
- Mmap write-fault path: `ubifs_vm_page_mkwrite()`.
- Operation tables: `ubifs_file_address_operations`, `ubifs_file_inode_operations`, `ubifs_symlink_inode_operations`, `ubifs_file_operations`.

Dependencies/integration:
- Uses compression/decompression from `compress.c`, crypto from `crypto.c`, and debug checks from `debug.h`.
- Heavily coupled to budgeting, journal write/truncate paths, inode dirtying rules, writeback, folio APIs, fscrypt symlink helpers, and generic VFS file helpers.
- Bulk-read depends on TNC helpers (`ubifs_tnc_get_bu_keys()`, `ubifs_tnc_bulk_read()`) and per-FS scratch `c->bu`.

Risks:
- Budget correctness is distributed across folio flags, dirty state, inode dirty state, and fast/slow path fallbacks; mismatches can leak or under-account reserved space.
- `ubifs_writepage()`’s synced-size logic is central to crash consistency; bypassing it would allow committed pages beyond on-flash inode size.
- Truncation races are subtle; comments explicitly document reliance on page locking and the `ui_size` shadow.
- `ubifs_dirty_folio()` asserts that pages are never dirtied without prior UBIFS budgeting.

Study notes:
- `ui->ui_size` is the internal authoritative size used under `ui_mutex`; `inode->i_size` may transiently move outside that lock during truncate paths.
- Bulk-read is purely an optimization and self-disables when access stops being sequential or layout is unsuitable.
- `ubifs_update_time()` only expects atime updates because UBIFS sets `S_NOCMTIME` and manages mtime/ctime itself.

## `sources/bpf-next/fs/ubifs/find.c`
Purpose: LEB selection logic for GC, free-space allocation, and index allocation/consolidation. It searches lprops heaps/lists first, then scans the LPT as fallback.

Important symbols/configuration:
- `struct scan_data`: scan callback input/output for minimum space, empty-LEB allowance, selected `lnum`, and index exclusion.
- `valuable()`: heuristic deciding whether scanned lprops should be cached in memory.
- Dirty-space selection: `scan_for_dirty_cb()`, `scan_for_dirty()`, `ubifs_find_dirty_leb()`.
- Free-space selection: `scan_for_free_cb()`, `do_find_free_space()`, `ubifs_find_free_space()`.
- Index-specific allocation: `scan_for_idx_cb()`, `scan_for_leb_for_idx()`, `ubifs_find_free_leb_for_idx()`.
- Dirty-index reuse/consolidation: `ubifs_save_dirty_idx_lnums()`, `find_dirty_idx_leb()`, `get_idx_gc_leb()`, `find_dirtiest_idx_leb()`, `ubifs_find_dirty_idx_leb()`.

Dependencies/integration:
- Depends on lprops/LPT APIs (`ubifs_get_lprops()`, `ubifs_change_lp()`, `ubifs_lpt_scan_nolock()`, lookup helpers, fast-find helpers) and budgeting state like `c->bi.min_idx_lebs`, `c->lst.*`, `c->freeable_cnt`.
- Integrates directly with GC, budgeting, commit, trivial index GC, and eraseblock unmap flows.

Risks:
- Correctness depends on careful reservation of empty LEBs for index growth; many paths explicitly exclude index LEBs or free LEBs depending on caller intent.
- `taken_empty_lebs` is temporarily adjusted before `ubifs_change_lp()` to close a race with dropped `space_lock`; comments note transient accounting skew.
- Free+dirty equal to full LEB is treated specially because such LEBs may already be unmapped or still have obsolete-on-paper data due to write buffers.
- Heuristic choices like `half_leb_size` preference for dirty index LEBs affect wear/performance tradeoffs.

Study notes:
- “Taken” is the central reservation flag; most selectors return an lprops then immediately mark it `LPROPS_TAKEN`.
- There are separate policies for “need dirty space for GC” vs “need truly free space for writing” vs “need empty/freeable space for index”.
- `ubifs_save_dirty_idx_lnums()` snapshots dirty index LEB ordering at commit start by converting cached lprops pointers into LEB numbers after sorting.
