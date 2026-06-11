## `sources/bpf-next/fs/ext4/xattr.c`
- Purpose: core ext4 extended-attribute engine for get/list/set/delete, supporting three storage modes visible here: in-inode xattrs, shared external xattr blocks via `i_file_acl`, and large-value EA inodes.
- Important symbols: `check_xattrs()` and `ext4_xattr_check_block()` validate on-disk structures and checksums; `xattr_find_entry()` performs name lookup; `ext4_xattr_get()` / `ext4_listxattr()` are read-side entry points; `ext4_xattr_set_handle()` / `ext4_xattr_set()` implement transactional mutation; `ext4_expand_extra_isize_ea()` reflows inode xattrs when inode extra size grows.
- Large-value path: `ext4_xattr_inode_*` routines overload inode timestamps/version fields to store EA inode refcount/hash, read/write EA inode payloads, cache by content hash, and manage quota/refcount/orphan state. `ext4_xattr_inode_lookup_create()` deduplicates identical large values.
- Shared-block path: `ext4_xattr_block_cache_insert/find()` and `ext4_xattr_cmp()` enable block sharing by whole-block hash/content match; `ext4_xattr_release_block()` decrements or frees shared EA blocks; `ext4_xattr_rehash()` recomputes block hash after edits.
- Dependencies/integration: tightly coupled to ext4 journaling (`handle_t`, `ext4_journal_*`), inode/block allocation, quota, mbcache, metadata checksum support, fast-commit exclusion, inline-data handling, and xattr handlers declared in companion files.
- Risks: many corruption and race edges are handled manually here: offset arithmetic, refcount wraparound, replay across journal restarts, block-sharing races, quota rollback, and legacy Lustre/signed-hash compatibility. The code deliberately mutates in-memory entry fields during teardown to prevent duplicate decrements across transaction restarts.
- Study notes: follow the main write path in order `ext4_xattr_set_handle()` -> ibody/block lookup -> `ext4_xattr_ibody_set()` / `ext4_xattr_block_set()` -> `ext4_xattr_set_entry()`. For read path, compare `ext4_xattr_ibody_get()` versus `ext4_xattr_block_get()`. The comments at top describe the on-disk layout and locking model accurately.

## `sources/bpf-next/fs/ext4/xattr.h`
- Purpose: ext4 xattr on-disk ABI/header definitions plus helper macros and public prototypes used by the ext4 xattr subsystem.
- Important symbols: `struct ext4_xattr_header`, `ext4_xattr_ibody_header`, `ext4_xattr_entry`; name-index constants such as `EXT4_XATTR_INDEX_USER`, `..._SECURITY`, `..._HURD`; size/layout macros `EXT4_XATTR_LEN`, `EXT4_XATTR_NEXT`, `EXT4_XATTR_SIZE`, `IHDR`, `IFIRST`, `BFIRST`.
- Configuration hooks: `CONFIG_EXT4_FS_SECURITY` gates `ext4_init_security()`, `CONFIG_LOCKDEP` gates `ext4_xattr_inode_set_class()`. `EXT4_INODE_HAS_XATTR_SPACE()` encodes whether inline xattrs can exist in the inode.
- Integration role: exposes the lock helpers `ext4_write_lock_xattr()` / `...unlock...`, public APIs like `ext4_xattr_get/set`, deletion helpers, cache lifecycle, and inode-space expansion used by the rest of ext4.
- Risks: macros perform raw pointer arithmetic over packed on-disk data; callers must validate bounds before use. `EXT4_XATTR_SIZE_MAX` is intentionally larger than current UAPI max for corruption checking, so “allowed for consistency checks” and “user-settable” are not the same concept.
- Study notes: read this header alongside `xattr.c`; the meaning of `e_value_offs`, `e_value_inum`, and `e_hash` is central to understanding inline, block-backed, and EA-inode-backed values.

## `sources/bpf-next/fs/ext4/xattr_hurd.c`
- Purpose: xattr handler adapter for GNU/Hurd-prefixed ext4 attributes.
- Important symbols: `ext4_xattr_hurd_list()` only exposes names when mount option `XATTR_USER` is enabled; `ext4_xattr_hurd_get/set()` delegate to generic ext4 helpers with `EXT4_XATTR_INDEX_HURD`; `ext4_xattr_hurd_handler` publishes the handler table with `XATTR_HURD_PREFIX`.
- Dependencies/integration: plugs into `ext4_xattr_handler_map` / `ext4_xattr_handlers` in `xattr.c`; relies on VFS xattr handler callbacks and ext4 mount-option testing.
- Risks: policy is minimal and entirely mount-option based; there is no extra permission logic beyond the generic VFS/ext4 layers visible here.
- Study notes: this file is a thin namespace shim; compare with `xattr_user.c` because it follows the same enable/dispatch pattern.

## `sources/bpf-next/fs/ext4/xattr_security.c`
- Purpose: ext4 security-label xattr handler plus inode-creation security initialization hook.
- Important symbols: `ext4_xattr_security_get/set()` delegate to index `EXT4_XATTR_INDEX_SECURITY`; `ext4_initxattrs()` iterates an LSM-provided `struct xattr` array and writes each entry via `ext4_xattr_set_handle(..., XATTR_CREATE)`; `ext4_init_security()` bridges ext4 to `security_inode_init_security()`.
- Dependencies/integration: tied to Linux Security Module infrastructure and ext4 journaling because initialization happens inside an existing transaction handle.
- Risks: partial failure in `ext4_initxattrs()` stops the loop; callers must treat inode setup as failed/rollback-capable. The code assumes the passed handle has enough credits for all LSM-emitted attrs.
- Study notes: this is the link between generic LSM labeling and the generic ext4 xattr engine in `xattr.c`.

## `sources/bpf-next/fs/ext4/xattr_trusted.c`
- Purpose: handler for `trusted.*` ext4 xattrs.
- Important symbols: `ext4_xattr_trusted_list()` exposes names only to `CAP_SYS_ADMIN`; `ext4_xattr_trusted_get/set()` dispatch to generic ext4 helpers with `EXT4_XATTR_INDEX_TRUSTED`; `ext4_xattr_trusted_handler` publishes `XATTR_TRUSTED_PREFIX`.
- Dependencies/integration: standard VFS xattr handler registration plus Linux capability checks.
- Risks: list visibility is capability-gated, but get/set authorization beyond this shim depends on the surrounding VFS/ext4 enforcement path.
- Study notes: another namespace adapter; compare with `user` and `hurd` handlers to see how ext4 separates per-prefix policy from common storage code.

## `sources/bpf-next/fs/ext4/xattr_user.c`
- Purpose: handler for user-visible `user.*` ext4 xattrs.
- Important symbols: `ext4_xattr_user_list()` and `ext4_xattr_user_get/set()` are all gated by mount option `XATTR_USER`; operations delegate to generic ext4 helpers with `EXT4_XATTR_INDEX_USER`; `ext4_xattr_user_handler` publishes `XATTR_USER_PREFIX`.
- Dependencies/integration: standard VFS xattr handler path and ext4 mount-option parsing.
- Risks: if `XATTR_USER` is disabled, all access returns `-EOPNOTSUPP`; callers should distinguish this from missing attributes (`-ENODATA`).
- Study notes: simplest ext4 xattr handler variant; useful as the baseline before studying security/trusted behavior.

## `sources/bpf-next/fs/f2fs/Kconfig`
- Purpose: build-time feature matrix for F2FS.
- Important configuration: `F2FS_FS` enables the filesystem and selects core dependencies like `BUFFER_HEAD`, `CRC32`, `FS_IOMAP`; xattr/security/ACL/compression features are split into `F2FS_FS_XATTR`, `F2FS_FS_POSIX_ACL`, `F2FS_FS_SECURITY`, `F2FS_FS_COMPRESSION`, plus algorithm toggles `..._LZO`, `..._LZORLE`, `..._LZ4`, `..._LZ4HC`, `..._ZSTD`.
- Other notable options: `F2FS_STAT_FS`, `F2FS_CHECK_FS`, `F2FS_FAULT_INJECTION`, `F2FS_IOSTAT`, `F2FS_UNFAIR_RWSEM`. Several runtime/debug behaviors in the C files are visibly conditioned on these configs.
- Integration role: drives which source files are compiled and which helper libraries are selected; for example xattr support is pulled in automatically for fs encryption.
- Risks: feature combinations matter. Compression algorithms, xattrs, ACLs, and security labels are independently switchable, so code paths must tolerate absent backends.
- Study notes: read together with the Makefile to map symbols to object files.

## `sources/bpf-next/fs/f2fs/Makefile`
- Purpose: object composition for the `f2fs.o` built-in/module.
- Important mapping: unconditional core objects include `checkpoint.o`, `gc.o`, `data.o`, `node.o`, `segment.o`, `recovery.o`; optional objects include `debug.o` under `CONFIG_F2FS_STAT_FS`, `xattr.o` under `CONFIG_F2FS_FS_XATTR`, `acl.o` under `CONFIG_F2FS_FS_POSIX_ACL`, `compress.o` under `CONFIG_F2FS_FS_COMPRESSION`, and `iostat.o` under `CONFIG_F2FS_IOSTAT`.
- Integration role: confirms that the ACL implementation here depends on xattr support being enabled separately, and that compression is a distinct subsystem rather than always-on core logic.
- Risks: none in logic, but it encodes build reachability. For research, it is the quickest way to tell whether a source file is optional or unconditional.
- Study notes: use this file to bound cross-file analysis; for example `compress.c` only exists when compression is configured.

## `sources/bpf-next/fs/f2fs/acl.c`
- Purpose: F2FS POSIX ACL serialization, retrieval, mutation, inheritance, and mode synchronization.
- Important symbols: `f2fs_acl_size()` / `f2fs_acl_count()` define the on-disk packed format size rules; `f2fs_acl_from_disk()` and `f2fs_acl_to_disk()` convert between packed F2FS ACL blobs and `struct posix_acl`; `__f2fs_get_acl()` / `f2fs_get_acl()` and `__f2fs_set_acl()` / `f2fs_set_acl()` bridge ACLs to the xattr layer.
- Integration role: ACLs are stored as F2FS xattrs using `F2FS_XATTR_INDEX_POSIX_ACL_ACCESS` or `...DEFAULT`, via `f2fs_getxattr()` / `f2fs_setxattr()`. `f2fs_init_acl()` applies default ACL inheritance during inode creation and updates mode bits.
- Important behavior: `f2fs_acl_update_mode()` and `f2fs_acl_create_masq()` reconcile ACL contents with inode permission bits, including clearing `S_ISGID` when group privilege conditions are not met.
- Risks: strict packed-format validation is necessary; malformed sizes, versions, or tags return `-EINVAL`. Access ACL changes can transiently stage mode updates through `FI_ACL_MODE`, so correctness depends on caller sequencing.
- Study notes: the code is split cleanly into serialization, get/set plumbing, and inheritance helpers. Compare `f2fs_acl_create()` with generic POSIX ACL logic to see where filesystem-specific xattr I/O starts.

## `sources/bpf-next/fs/f2fs/acl.h`
- Purpose: on-disk ACL format definitions and ACL API exposure for F2FS.
- Important symbols: `F2FS_ACL_VERSION`, `struct f2fs_acl_header`, `f2fs_acl_entry`, `f2fs_acl_entry_short`; public hooks `f2fs_get_acl`, `f2fs_set_acl`, `f2fs_init_acl`.
- Configuration role: `CONFIG_F2FS_FS_POSIX_ACL` gates the real declarations; otherwise the header stubs ACL support out and makes `f2fs_init_acl()` a no-op.
- Integration role: this header is the ABI contract between `acl.c` and the rest of F2FS/VFS ACL code.
- Risks: packed layout compatibility matters; changes here affect on-disk ACL encoding.
- Study notes: pair this with `acl.c` to understand why some entries use the short form and others carry `e_id`.

## `sources/bpf-next/fs/f2fs/checkpoint.c`
- Purpose: major checkpointing, metadata I/O, dirty-inode/orphan tracking, and checkpoint-thread orchestration for F2FS.
- Important symbols: meta-folio helpers `f2fs_grab_meta_folio()`, `f2fs_get_meta_folio()`, `f2fs_ra_meta_pages()`; block validation `f2fs_is_valid_blkaddr()`; checkpoint loading `validate_checkpoint()` and `f2fs_get_valid_checkpoint()`; checkpoint write path `block_operations()` -> `do_checkpoint()` -> `f2fs_write_checkpoint()`.
- Locking/instrumentation: wrapper functions `f2fs_down_*_trace()` / `f2fs_up_*_trace()` combine rwsem locking with elapsed-time tracing and temporary priority uplift. The file actively measures long checkpoint/lock stalls.
- State management: maintains dirty inode/orphan/radix-tree tracking via `__add_ino_entry()`, `f2fs_add_orphan_inode()`, `f2fs_release_ino_entry()`, and related helpers; manages checkpoint flags in `update_ckpt_flags()`.
- Integration role: central coordination point for NAT/SIT flushing, summary writing, orphan recovery, quota flushing, merged write submission, device-cache flush, and checkpoint request coalescing via `f2fs_issue_checkpoint()` and the dedicated checkpoint kthread.
- Risks: correctness depends on ordering across many locks (`cp_rwsem`, `cp_global_sem`, `node_change`, `node_write`, quota semaphores) and on exact persistence sequencing. Error handling often escalates to `SBI_NEED_FSCK`, `f2fs_handle_error()`, or checkpoint stop, so malformed metadata or I/O failures are high impact.
- Study notes: separate read-side boot recovery (`f2fs_get_valid_checkpoint()`, orphan recovery) from write-side checkpoint creation. The comments around `block_operations()` and `do_checkpoint()` are especially helpful for understanding the consistency protocol.

## `sources/bpf-next/fs/f2fs/compress.c`
- Purpose: F2FS filesystem-level compression subsystem, covering cluster assembly, backend dispatch, write-time compression, read-time decompression, cacheing of compressed pages, and memory-pool/cache setup.
- Important symbols: `struct f2fs_compress_ops` abstracts algorithm backends; implemented backends here are LZO, LZO-RLE, LZ4/LZ4HC, and ZSTD, each with init/compress/decompress hooks and optional level validation. `f2fs_compress_pages()` and `f2fs_decompress_cluster()` are the core codec drivers.
- Data model: files are processed in clusters (`cluster_idx`, `cluster_size`, `log_cluster_size`); helpers such as `offset_in_cluster()`, `cluster_idx()`, `f2fs_cluster_can_merge_page()`, and `f2fs_sanity_check_cluster()` enforce cluster structure. `COMPRESS_ADDR` marks compressed clusters in data-node mappings.
- Write path: `f2fs_write_multi_pages()` decides whether a full cluster can be compressed; if yes it builds compressed pages and writes them through `f2fs_write_compressed_pages()`, otherwise it falls back to `f2fs_write_raw_pages()`. Overwrite/truncate paths use `f2fs_prepare_compress_overwrite()` and `f2fs_truncate_partial_cluster()`.
- Read path: compressed data pages complete through `f2fs_end_read_compressed_page()`, which triggers `f2fs_decompress_cluster()` once the full compressed cluster has arrived. Optional checksum verification and fs-verity verification are integrated before pages are marked uptodate.
- Memory/caching: uses a page mempool (`compress_page_pool`), per-sb page-array slab, `cic_entry_slab`/`dic_entry_slab`, `vm_map_ram` mappings for contiguous buffers, and an optional compressed-page cache via `COMPRESS_MAPPING()` and `f2fs_cache_compressed_page()`.
- Risks: many failure-sensitive transitions exist around page ownership, writeback state, bounce-page encryption, late freeing from worker context, and cluster/block mapping updates. Corruption checks are present for compressed length, checksum, and cluster layout, and several failures promote fsck-required state.
- Study notes: follow the lifecycle of `compress_ctx` versus `decompress_io_ctx`; that split explains most ownership rules. The fastest route through the file is backend table -> `f2fs_write_multi_pages()` -> `f2fs_write_compressed_pages()` for write-side, then `f2fs_end_read_compressed_page()` -> `f2fs_decompress_cluster()` -> `f2fs_decompress_end_io()` for read-side.
