## `sources/bpf-next/fs/erofs/super.c`
- **Purpose:** Core EROFS superblock and mount lifecycle code: mount option parsing, superblock validation/loading, device table discovery, inode cache management, exportfs hooks, and module init/exit.
- **Important symbols/config:** `erofs_read_superblock()`, `erofs_fc_fill_super()`, `erofs_fc_parse_param()`, `erofs_scan_devices()`, `erofs_sops`, `erofs_fs_type`; mount params include `user_xattr`, `acl`, `cache_strategy`, `dax`, `device`, `fsid`, `domain_id`, `directio`, `fsoffset`, `inode_share`. Many paths are gated by `CONFIG_EROFS_FS_ZIP`, `CONFIG_EROFS_FS_XATTR`, `CONFIG_EROFS_FS_ONDEMAND`, `CONFIG_EROFS_FS_BACKED_BY_FILE`, `CONFIG_FS_DAX`.
- **Dependencies:** Uses xattr setup from `xattr.h`, compression setup via `z_erofs_*`, fscache/file-backed/block-backed I/O helpers, sysfs registration, shrinker registration, exportfs, fs context parsing, DAX helpers, and IDR-managed extra device state.
- **Integration role:** This is the EROFS entrypoint tying together on-disk format checks, mount policy, backing device/file setup, internal inode acquisition (`packed_nid`, `metabox_nid`, root), sysfs naming/registration, and shutdown cleanup (`put_super`, `kill_sb`, module teardown).
- **Risks:** Heavy feature interaction surface: DAX vs `inode_share`, file-backed nesting limits, extra device table mismatch, 48-bit/metabox marked experimental, fscache deprecated, blocksize/fsoffset alignment constraints, and many partial cleanups on error paths that must stay balanced.
- **Study notes:** Follow mount flow in order: `erofs_init_fs_context()` -> param parse -> `get_tree_*` -> `erofs_fc_fill_super()` -> `erofs_read_superblock()` -> `z_erofs_init_super()`/xattr prefix init/sysfs. The inode cache/free paths and device-context ownership are central for lifetime reasoning.

## `sources/bpf-next/fs/erofs/sysfs.c`
- **Purpose:** Defines EROFS global and per-superblock sysfs attributes, including feature advertisement and runtime tuning knobs.
- **Important symbols/config:** `struct erofs_attr`, attribute macros, `erofs_attr_show()`, `erofs_attr_store()`, `erofs_register_sysfs()`, `erofs_init_sysfs()`. Exposes per-sb knobs like `dir_ra_bytes`, `sync_decompress`, `drop_caches`; global `accel`; feature files such as `compr_cfgs`, `fragments`, `48bit`, `metabox`.
- **Dependencies:** Depends on `struct erofs_sb_info` layout offsets, compression helpers (`z_erofs_shrink_scan()`, crypto engine enable/disable/show), kernel kobject/kset/sysfs APIs, and superblock sysfs naming from `super.c`.
- **Integration role:** Publishes runtime state/control for mounted EROFS instances under the filesystem-wide sysfs hierarchy and provides a stable place to observe supported on-disk features.
- **Risks:** Offset-based generic attribute access is compact but fragile if struct layouts change; `attr.name` string matching for `sync_decompress` validation is easy to overlook; write handlers directly mutate live mount state and must remain range-checked.
- **Study notes:** There are three object layers: root kset `erofs`, per-mount `s_kobj`, and `features` object. Cleanup correctness depends on `kobject_put()` plus completion-based release synchronization.

## `sources/bpf-next/fs/erofs/xattr.c`
- **Purpose:** Implements EROFS extended attribute discovery, lookup, listing, prefix-table loading, POSIX ACL access, and inode-share fingerprint extraction.
- **Important symbols/config:** `erofs_init_inode_xattrs()`, `erofs_getxattr()`, `erofs_listxattr()`, `erofs_xattr_iter_inline()/shared()`, `erofs_xattr_prefixes_init()`, `erofs_xattr_handlers`, `erofs_get_acl()`, `erofs_xattr_fill_inode_fingerprint()`. Uses inode flags `EROFS_I_EA_INITED_BIT` / `EROFS_I_BL_XATTR_BIT` for one-time initialization.
- **Dependencies:** Relies on on-disk xattr headers/entries, metabuf reads, prefix metadata loaded from superblock-controlled locations, Linux xattr handler framework, XXH32-based xattr-name filtering, and optional POSIX ACL/security/page-cache-share configs.
- **Integration role:** Provides `sb->s_xattr` handlers wired in `super.c`, initializes per-inode shared xattr ID arrays lazily, and enables higher-level features like ACLs and page-cache sharing through special xattrs.
- **Risks:** Parsing is corruption-sensitive: shared-count bounds, entry size validation, long-prefix index bounds, and metabox/plain source selection all matter. Concurrency relies on bit locks and barriers; incorrect ordering would expose partially initialized xattr state.
- **Study notes:** The lookup path is two-stage: inline xattrs first, then shared xattrs referenced via IDs. The prefix system is important because long prefixes split into `base_index + infix + name`, which affects both list and get matching semantics.

## `sources/bpf-next/fs/erofs/xattr.h`
- **Purpose:** Small interface header for EROFS xattr/ACL helpers with config-dependent stubs.
- **Important symbols/config:** Declares `erofs_xattr_handlers`, `erofs_xattr_prefixes_init/cleanup()`, `erofs_listxattr()`, `erofs_get_acl()`, `erofs_xattr_fill_inode_fingerprint()`, `erofs_inode_has_noacl()`. `CONFIG_EROFS_FS_XATTR` and `CONFIG_EROFS_FS_POSIX_ACL` determine whether real implementations or null/stub forms are used.
- **Dependencies:** Includes `internal.h`, POSIX ACL xattr definitions, and generic xattr APIs.
- **Integration role:** Centralizes optional xattr/ACL ABI used by mount setup, inode operations, and page-cache-share support without forcing callers to scatter `#ifdef`s.
- **Risks:** The null-macro pattern (`erofs_listxattr`, `erofs_get_acl`) means callers must tolerate function-pointer-like `NULL` forms correctly; misuse would show up as build-time or indirect-call issues.
- **Study notes:** This file is mostly about feature gating and linkage shape rather than behavior.

## `sources/bpf-next/fs/erofs/zdata.c`
- **Purpose:** Main compressed-data read/decompression engine for EROFS: pcluster tracking, cache binding, I/O submission, decompression scheduling, readahead, and managed-cache shrink interactions.
- **Important symbols/config:** `struct z_erofs_pcluster`, `struct z_erofs_frontend`, `struct z_erofs_backend`, `z_erofs_init_super()`, `z_erofs_pcluster_begin/end()`, `z_erofs_submit_queue()`, `z_erofs_decompress_pcluster()`, `z_erofs_runqueue()`, `z_erofs_read_folio()`, `z_erofs_readahead()`, `z_erofs_aops`. Optional per-CPU kthread workers are gated by `CONFIG_EROFS_FS_PCPU_KTHREAD`; cache management hooks via `z_erofs_cache_aops`.
- **Dependencies:** Deeply tied to `zmap.c` mapping results, decompressor backends (`z_erofs_decomp[]`), pagepool helpers from `zutil.c`, xarray-managed pcluster cache, managed cache inode from `z_erofs_init_super()`, file/block/fscache bio submission helpers, and kernel workqueue/kthread/RCU primitives.
- **Integration role:** Converts logical compressed extents into physical bios and decompressed folio completion. It is the bridge between EROFS compressed extent metadata and the VFS address-space read path.
- **Risks:** Very concurrency-heavy: lockref lifetime, pcluster XArray races, RCU-delayed frees, mixed sync/async decompression, in-place I/O reuse, and managed-cache folio attachment/detachment. Error handling must preserve folio completion and page ownership across many fast/slow paths.
- **Study notes:** Split the file mentally into four subsystems: pcluster allocation/cache, worker/workqueue setup, frontend scan/attachment logic, and backend decompression/completion. The `mode` state (`INFLIGHT`, `FOLLOWED`, `FOLLOWED_NOINPLACE`) is key to understanding when in-place I/O is safe.

## `sources/bpf-next/fs/erofs/zmap.c`
- **Purpose:** Maps compressed EROFS file logical offsets to compressed extents/pclusters, for both legacy full/compact lcluster indexes and extent-based format.
- **Important symbols/config:** `z_erofs_map_blocks_iter()`, `z_erofs_fill_inode()`, `z_erofs_map_blocks_fo()`, `z_erofs_map_blocks_ext()`, `z_erofs_load_full_lcluster()`, `z_erofs_load_compact_lcluster()`, `z_erofs_get_extent_compressedlen()`, `z_erofs_get_extent_decompressedlen()`, `z_erofs_iomap_report_ops`. Uses per-inode compressed metadata fields like `z_advise`, `z_lclusterbits`, `z_algorithmtype[]`, `z_fragmentoff`, `z_tailextent_headlcn`.
- **Dependencies:** Consumes on-disk compressed map headers/index records/extents, metabuf readers, tracing, and superblock feature flags such as big pcluster support. Its outputs drive `zdata.c`.
- **Integration role:** This is the authoritative decoder of EROFS compressed layout metadata. It fills `struct erofs_map_blocks` with logical extent start/length, physical address/length, algorithm choice, and fragment/meta flags for read path and fiemap/iomap reporting.
- **Risks:** Dense format decoding with multiple legacy/feature variants makes corruption handling subtle: lookback distances, compacted-bit unpacking, head/nonhead transitions, fragment/tailpacking interactions, and algorithm/length sanity checks must all stay consistent.
- **Study notes:** Start from `z_erofs_map_blocks_iter()` and branch by layout: extents vs full/compact lcluster indexes. The sanity checker at the end is important because much of the earlier parsing trusts packed on-disk bitfields.

## `sources/bpf-next/fs/erofs/zutil.c`
- **Purpose:** Shared utility layer for compressed EROFS: global temporary buffers, reserved-page pool, managed pcluster shrinker, and mounted-superblock registration for reclamation.
- **Important symbols/config:** `z_erofs_get_gbuf()/put_gbuf()`, `z_erofs_gbuf_growsize()`, `__erofs_allocpage()`, `erofs_release_pages()`, `erofs_shrinker_register()/unregister()`, `erofs_init_shrinker()`, global `erofs_global_shrink_cnt`. Module params: `global_buffers`, `reserved_pages`.
- **Dependencies:** Uses per-CPU selection, page allocation/vmap, reserved page recycling, kernel shrinker API, and `z_erofs_shrink_scan()` from `zdata.c`.
- **Integration role:** Supplies common memory-management infrastructure used by compressed read/decompression paths and system-wide reclaim. The shrinker walks all mounted EROFS instances to reclaim cached pclusters fairly.
- **Risks:** Buffer growth and reserved-page accounting are shared global state; partial allocation failures require careful cleanup. Shrinker fairness relies on list rotation and `umount_mutex`; reclaim/umount races are explicitly managed here.
- **Study notes:** The global buffer pool and shrinker are separate concerns in one file. For read-path behavior, `__erofs_allocpage()` and `erofs_release_pages()` matter most; for cache reclamation, focus on the mounted-superblock list and `erofs_shrink_scan()` loop.

## `sources/bpf-next/fs/eventfd.c`
- **Purpose:** Implements `eventfd` kernel object and syscalls, providing a 64-bit counter file descriptor for event notification between user space and kernel subsystems.
- **Important symbols/config:** `struct eventfd_ctx`, `eventfd_signal_mask()`, `eventfd_ctx_do_read()`, `eventfd_ctx_remove_wait_queue()`, `eventfd_read()`, `eventfd_write()`, `eventfd_ctx_fdget()/fileget()`, `do_eventfd()`, syscalls `eventfd2`/`eventfd`. Supports `EFD_SEMAPHORE`, `EFD_NONBLOCK`, `EFD_CLOEXEC`; fdinfo support under `CONFIG_PROC_FS`.
- **Dependencies:** Uses anon inodes, wait queues, krefs, poll semantics, IDA-assigned IDs, fd helper macros (`FD_PREPARE`, `fd_publish`), and user-copy helpers.
- **Integration role:** Serves as a generic kernel/userspace signaling primitive and a pollable file object. Other kernel code can signal it via exported APIs without sleeping.
- **Risks:** Counter semantics are subtle: user writes may block on overflow avoidance, kernel `eventfd_signal_mask()` intentionally allows saturation at `ULLONG_MAX`, and recursion via nested waitqueue wakeups is guarded by `current->in_eventfd`.
- **Study notes:** Separate user-path semantics from kernel-signal semantics. The lock on `ctx->wqh` protects both count and wakeups; many comments explain the polling memory-order assumptions.

## `sources/bpf-next/fs/eventpoll.c`
- **Purpose:** Full `epoll` implementation: monitored-fd registration, ready-list management, callback-driven wakeups, nested-epoll loop prevention, event delivery, and optional busy-poll tuning.
- **Important symbols/config:** `struct eventpoll`, `struct epitem`, `struct eppoll_entry`, `ep_insert()`, `ep_remove()`, `ep_modify()`, `ep_poll_callback()`, `ep_send_events()`, `ep_poll()`, `do_epoll_ctl()`, `do_epoll_wait()`, cycle/path checks (`ep_loop_check*`, `reverse_path_check*`). `CONFIG_NET_RX_BUSY_POLL`, `CONFIG_PM_SLEEP`, `CONFIG_PROC_FS`, `CONFIG_COMPAT`, `CONFIG_SYSCTL`, `CONFIG_DEBUG_LOCK_ALLOC` all alter behavior.
- **Dependencies:** Built on VFS poll/waitqueue hooks, RB trees, RCU/hlist linkage from watched files back to epoll, wakeup sources, sysctl, anon inodes, signal-mask helpers, and NAPI busy-poll support.
- **Integration role:** Central readiness multiplexer for Linux. It attaches poll wait entries to arbitrary pollable files, collects readiness in `rdllist`/`ovflist`, and exports the `epoll_create*`, `epoll_ctl`, `epoll_wait`, `epoll_pwait*` syscalls.
- **Risks:** This is race-sensitive core kernel code: three-tier locking (`epnested_mutex` -> `ep->mtx` -> `ep->lock`), RCU-protected waitqueue teardown, nested epoll cycle/path explosion control, wakeup-source lifetime, and ready-list overflow handling during userspace copies.
- **Study notes:** The core flow is: `epoll_ctl(ADD)` allocates `epitem` and installs poll callbacks; target wakeups hit `ep_poll_callback()`; wait syscalls drain ready events through `ep_send_events()`. The large comments are essential because the correctness argument is mostly about lock ordering and wakeup races, not just data structures.
