## `sources/bpf-next/fs/buffer.c`
- **Purpose:** Core Linux buffer-head implementation for block-backed folios and block devices. It handles buffer locking, async/sync I/O completion, dirty/writeback state propagation, metadata-buffer fsync support, block cache lookup/LRU, buffer allocation/freeing, block read/write helpers, truncate/invalidate paths, and submission of `bio`s from `buffer_head`s.
- **Important symbols:** `touch_buffer()`, `__lock_buffer()`, `unlock_buffer()`, `buffer_check_dirty_writeback()`, `end_buffer_*()`, `mark_buffer_async_{read,write}()`, metadata-list API `mmb_*()`, `block_dirty_folio()`, `folio_alloc_buffers()`, `grow_buffers()`, `bdev_getblk()`, `__bread_gfp()`, `block_invalidate_folio()`, `create_empty_buffers()`, `__block_write_full_folio()`, `__block_write_begin_int()`, `block_read_full_folio()`, `block_page_mkwrite()`, `submit_bh_wbc()`, `try_to_free_buffers()`, `alloc_buffer_head()/free_buffer_head()`, `buffer_init()`.
- **Dependencies/config:** Heavy dependence on folio/pagecache, block layer (`bio`, `blk_opf_t`, writeback), fscrypt/fsverity post-read processing, per-CPU LRUs, memcg accounting, and filesystem-provided `get_block_t`/`iomap`. Exported symbols indicate this file is a shared kernel substrate for many filesystems.
- **Integration role:** Bridges filesystem block mapping to low-level block I/O and keeps folio state coherent with per-buffer state. Also provides generic implementations used by buffer-head filesystems for `read_folio`, `write_begin/end`, `writeback`, `truncate`, `fsync`, and block device buffer caching.
- **Risks:** Dense lock/refcount state machine with races around folio lock vs `i_private_lock`, async end-io completion, migration (`BH_Migrate`), dirty folio vs dirty buffers coherence, and error recovery in partial allocation/writeback paths. A lot of correctness relies on bit flags and memory barriers (`smp_mb`, atomic bit ops).
- **Study notes:** Read in clusters: (1) locking/end-io helpers, (2) `mmb_*` metadata list, (3) buffer cache/LRU lookup, (4) folio/buffer creation and invalidation, (5) write path `__block_write_begin_int()` + `__block_write_full_folio()`, (6) read path `block_read_full_folio()`, (7) bio submission and lifetime rules.

## `sources/bpf-next/fs/cachefiles/Kconfig`
- **Purpose:** Build-time feature selection for CacheFiles, the filesystem-backed FS-Cache backend.
- **Important symbols/config:** `CACHEFILES` enables the module; `CACHEFILES_DEBUG` gates runtime debug controls; `CACHEFILES_ERROR_INJECTION` enables a sysctl-driven fault injector; `CACHEFILES_ONDEMAND` enables userspace-assisted cache-miss fetching.
- **Dependencies:** Requires `NETFS_SUPPORT`, `FSCACHE`, and `BLOCK`; error injection additionally needs `SYSCTL`.
- **Integration role:** Controls which source files and code paths are compiled, especially `error_inject.c` and `ondemand.c`.
- **Risks:** `CACHEFILES_ONDEMAND` materially changes behavior by shifting miss handling to userspace; `CACHEFILES_DEBUG` and fault injection expand operational/testing surface.
- **Study notes:** Match these symbols against `Makefile` conditionals and `#ifdef CONFIG_CACHEFILES_*` sections in `internal.h`, `daemon.c`, and `ondemand.c`.

## `sources/bpf-next/fs/cachefiles/Makefile`
- **Purpose:** Object composition for the `cachefiles` module.
- **Important symbols/config:** Base objects include `cache.o`, `daemon.o`, `interface.o`, `io.o`, `key.o`, `main.o`, `namei.o`, `security.o`, `volume.o`, `xattr.o`; optional `error_inject.o` and `ondemand.o` depend on config.
- **Dependencies:** Bound directly to Kconfig feature flags.
- **Integration role:** Shows module layering: control plane (`daemon`, `main`), FS-Cache bridge (`interface`, `io`), namespace and metadata (`namei`, `xattr`, `security`, `volume`), optional behavior (`ondemand`, error injection).
- **Risks:** None in logic, but it reveals that `internal.h` stitches together many internal cross-file entry points.
- **Study notes:** Useful as a map of subsystem boundaries before reading individual files.

## `sources/bpf-next/fs/cachefiles/cache.c`
- **Purpose:** High-level cache lifecycle management: register/unregister a cache, validate the backing filesystem, compute culling thresholds, check free space, and withdraw active objects/volumes.
- **Important symbols:** `cachefiles_add_cache()`, `cachefiles_has_space()`, `cachefiles_withdraw_cache()`, plus internal helpers `cachefiles_withdraw_objects()`, `cachefiles_withdraw_fscache_volumes()`, `cachefiles_withdraw_volumes()`, `cachefiles_sync_cache()`.
- **Dependencies:** Uses FS-Cache cache registration (`fscache_acquire_cache`, `fscache_add_cache`, withdraw/relinquish APIs), VFS path lookup/statfs/sync, security credential overrides, and directory helpers from `namei.c`.
- **Integration role:** Entry point after daemon `bind`; establishes `cache->mnt`, root directories (`cache`, `graveyard`), backing FS constraints, and runtime watermarks used by write/create paths.
- **Risks:** Backing filesystem capability checks are strict and central; mis-sized blocksize or unsupported inode ops abort registration. Withdrawal iterates shared lists under spinlocks and retry loops, so ordering and reference handling are critical.
- **Study notes:** Follow `cachefiles_add_cache()` together with `daemon.c:bind` and `volume.c` to understand startup; `cachefiles_has_space()` feeds culling and no-space counters used in write/create decisions.

## `sources/bpf-next/fs/cachefiles/daemon.c`
- **Purpose:** Implements the `/dev/cachefiles` daemon control interface used by `cachefilesd`.
- **Important symbols:** `cachefiles_daemon_fops`; open/release/read/write/poll handlers; command table `cachefiles_daemon_cmds`; config handlers for `frun/fcull/fstop/brun/bcull/bstop`, `dir`, `secctx`, `tag`, `bind`, `cull`, `inuse`, `debug`; lifecycle helpers `cachefiles_flush_reqs()`, `cachefiles_{get,put}_unbind_pincount()`.
- **Dependencies:** Capability check `CAP_SYS_ADMIN`, xarray for on-demand requests, security secctx conversion, current working directory for `cull`/`inuse`, and optional `ondemand.c` commands.
- **Integration role:** Central control plane. `open` allocates `struct cachefiles_cache`, sets defaults, and owns the singleton daemon session. `bind` transitions to live cache registration via `cachefiles_add_cache()`. `poll` exposes state-change/culling and on-demand request readiness.
- **Risks:** User-command parsing is intentionally simple; invalid state transitions are rejected but many operations depend on flag checks (`READY`, `DEAD`, `ONDEMAND_MODE`). Release ordering matters: it sets `DEAD`, may flush on-demand requests, then tears down via the unbind refcount path.
- **Study notes:** Use this file as the operator-facing API reference; the command table is the fastest way to discover supported control verbs and which subsystems they touch.

## `sources/bpf-next/fs/cachefiles/error_inject.c`
- **Purpose:** Registers a sysctl knob for runtime error injection.
- **Important symbols:** global `cachefiles_error_injection_state`, `cachefiles_register_error_injection()`, `cachefiles_unregister_error_injection()`, sysctl table `cachefiles/error_injection`.
- **Dependencies:** `CONFIG_CACHEFILES_ERROR_INJECTION`, sysctl core.
- **Integration role:** Supplies the backing state used by inline helpers in `internal.h` (`cachefiles_inject_{read,write,remove}_error()`).
- **Risks:** Very small, but faults affect many VFS operations across the module; behavior depends on bit interpretation in `internal.h`.
- **Study notes:** Read together with all `cachefiles_inject_*()` call sites to see which operations are faultable.

## `sources/bpf-next/fs/cachefiles/interface.c`
- **Purpose:** Implements `struct fscache_cache_ops` for CacheFiles: object allocation, lookup, withdraw, invalidation, resize, and write preparation.
- **Important symbols:** `cachefiles_alloc_object()`, ref helpers `cachefiles_{see,grab,put}_object()`, `cachefiles_adjust_size()`, `cachefiles_lookup_cookie()`, `cachefiles_resize_cookie()`, `cachefiles_commit_object()`, `cachefiles_clean_up_object()`, `cachefiles_withdraw_cookie()`, `cachefiles_invalidate_cookie()`, exported ops table `cachefiles_cache_ops`.
- **Dependencies:** FS-Cache cookies/volumes, object slab `cachefiles_object_jar`, key cooking, on-demand init/cleanup, tmpfile and xattr helpers, secure credential override.
- **Integration role:** This is the handshake layer between generic FS-Cache and CacheFiles-specific VFS objects. It creates `cachefiles_object`, resolves backing files, and defines how cookies are invalidated or retired.
- **Risks:** Object lifetime is subtle: `cookie->cache_priv`, `object->file`, tmpfile replacement, and list membership all change under concurrency. Invalidation swaps `object->file` while permitting I/O resumption, so stale references are a key concern.
- **Study notes:** Start with `cachefiles_cache_ops` then inspect each callback. `cachefiles_lookup_cookie()` and `cachefiles_withdraw_cookie()` are the main attach/detach flow.

## `sources/bpf-next/fs/cachefiles/internal.h`
- **Purpose:** Internal type definitions, feature shims, prototypes, debug/assert macros, and small inline helpers for the CacheFiles module.
- **Important symbols:** core structs `cachefiles_cache`, `cachefiles_volume`, `cachefiles_object`, `cachefiles_req`, `cachefiles_ondemand_info`; content enum `cachefiles_content`; cache flags (`READY`, `DEAD`, `CULLING`, `STATE_CHANGED`, `ONDEMAND_MODE`); error macros `cachefiles_io_error*`; credential wrappers `cachefiles_begin_secure()/end_secure()`.
- **Dependencies:** FS-Cache, security/cred, xarray, optional on-demand and error injection configs, tracepoints.
- **Integration role:** Defines the internal ABI across all cachefiles source files. It also centralizes optional-feature stubs so callers can stay simple when configs are disabled.
- **Risks:** Many invariants are implicit in flags, refcounts, and `object->file` / `ondemand` presence. The error macro marks the cache dead and may flush requests, so it has large side effects.
- **Study notes:** Read this before the `.c` files. It provides the state model, cross-file function map, and the config-conditioned behavior surface.

## `sources/bpf-next/fs/cachefiles/io.c`
- **Purpose:** Implements the netfs cache I/O backend for CacheFiles using `kiocb` direct I/O reads/writes and range occupancy queries.
- **Important symbols:** `struct cachefiles_kiocb`, `cachefiles_read_complete()`, `cachefiles_read()`, `cachefiles_query_occupancy()`, `cachefiles_write_complete()`, `__cachefiles_write()`, `cachefiles_write()`, `cachefiles_do_prepare_read()`, `__cachefiles_prepare_write()`, `cachefiles_issue_write()`, `cachefiles_end_operation()`, `cachefiles_begin_operation()`, `cachefiles_netfs_cache_ops`.
- **Dependencies:** netfs/FS-Cache request model, VFS `read_iter`/`write_iter`, `SEEK_DATA`/`SEEK_HOLE`, direct-I/O alignment (`CACHEFILES_DIO_BLOCK_SIZE`), fault injection, secure creds.
- **Integration role:** Converts netfs subrequests into cache file I/O, including partial-cache detection, zero-filling holes, deciding download-vs-cache reads, and prealloc/culling-aware write preparation.
- **Risks:** Direct-I/O alignment is strict; misfit writes are rejected with `-ENOBUFS`. Async completion and `object`/`file` lifetime are refcounted manually. Read behavior also depends on invalidation counters to reject stale data.
- **Study notes:** The most important logic is `cachefiles_do_prepare_read()` and `__cachefiles_prepare_write()`: they encode when the cache can satisfy a request and when the caller must download or punch holes/cull.

## `sources/bpf-next/fs/cachefiles/key.c`
- **Purpose:** Encodes FS-Cache cookie keys into filesystem-safe path component names.
- **Important symbols:** `cachefiles_cook_key()`, helper `how_many_hex_digits()`, encoding tables `cachefiles_charmap` and `cachefiles_filecharmap`.
- **Dependencies:** Cookie key bytes from FS-Cache; Linux naming limits (`NAME_MAX`).
- **Integration role:** Produces `object->d_name`, the stable filename used by `namei.c` lookup/create/commit flows.
- **Risks:** Multiple encodings exist: direct ASCII (`D...`), 32-bit chunk hex (`S...`/`T...`), and a custom base64-like scheme (`E<padding>...`). Correctness depends on deterministic encoding and safe length handling.
- **Study notes:** Understand the three encodings and why they are chosen: printable filenames are preferred, otherwise the shortest safe reversible representation.

## `sources/bpf-next/fs/cachefiles/main.c`
- **Purpose:** Module initialization/exit and miscdevice registration for CacheFiles.
- **Important symbols:** module param `cachefiles_debug`, global slab `cachefiles_object_jar`, `cachefiles_init()`, `cachefiles_exit()`, miscdevice `cachefiles_dev`.
- **Dependencies:** miscdevice core, slab allocator, optional error injection registration.
- **Integration role:** Brings up `/dev/cachefiles`, the object slab, and module-wide debug control; teardown reverses that order.
- **Risks:** Small file, but init ordering matters: error injection registration precedes device registration; slab allocation failure unwinds both.
- **Study notes:** Useful for understanding module entrypoints and where daemon open requests come from.

## `sources/bpf-next/fs/cachefiles/namei.c`
- **Purpose:** Backing filesystem namespace management: directory creation/pinning, file lookup/open/create, tmpfile commit, object deletion/burial, and daemon cull/in-use operations.
- **Important symbols:** inode-in-use markers `cachefiles_{mark,unmark}_inode_in_use()`, `cachefiles_get_directory()/put_directory()`, `cachefiles_bury_object()`, `cachefiles_delete_object()`, `cachefiles_create_tmpfile()`, `cachefiles_look_up_object()`, `cachefiles_commit_tmpfile()`, `cachefiles_cull()`, `cachefiles_check_in_use()`.
- **Dependencies:** VFS lookup/create/unlink/rename/tmpfile/link, security hooks, `S_KERNEL_FILE` as in-use marker, object/volume naming from other files.
- **Integration role:** Realizes the on-disk layout under `cache/volume/fanout/file`, protects active inodes from culling, and moves stale directories into a graveyard for deferred userspace cleanup.
- **Risks:** This file carries many namespace race paths: start/end create/remove/rename helpers, double-reference expectations, graveyard rename retry loop, and correct marking/unmarking of `S_KERNEL_FILE`.
- **Study notes:** Follow lifecycle transitions: lookup existing object, create tmpfile if absent/stale, commit tmpfile on success, bury or unlink on retirement/invalidation/culling.

## `sources/bpf-next/fs/cachefiles/ondemand.c`
- **Purpose:** Implements on-demand mode where userspace handles cache misses and gets per-object anonymous fds for population.
- **Important symbols:** anon-fd ops `cachefiles_ondemand_fd_*`, daemon commands `cachefiles_ondemand_copen()` and `cachefiles_ondemand_restore()`, request queue helpers `cachefiles_ondemand_send_req()`, `cachefiles_ondemand_daemon_read()`, `cachefiles_ondemand_get_fd()`, object state management (`OPEN/CLOSE/REOPENING/DROPPING`), `cachefiles_ondemand_init_object()`, `cachefiles_ondemand_clean_object()`, `cachefiles_ondemand_read()`.
- **Dependencies:** `CONFIG_CACHEFILES_ONDEMAND`, anon inode support, xarray request queues and marks, daemon poll/read/write path, object refcounts and unbind pinning.
- **Integration role:** Extends the normal cachefiles pipeline with a userspace protocol: enqueue OPEN/READ/CLOSE messages, hand the daemon anonymous fds, allow daemon writes into cache objects, and signal read completion via ioctl.
- **Risks:** Highest concurrency complexity in the cachefiles subset. There are explicit races between daemon death, xarray flush, `copen`, anon-fd release, and request completion; the code uses barriers, state flags, workqueues, and xarray marks to avoid orphaned or stale requests.
- **Study notes:** Read the protocol in order: OPEN request creation, daemon `read`, `copen` reply, anon-fd lifecycle, READ request generation/completion, CLOSE cleanup, then crash recovery via `restore`.

## `sources/bpf-next/fs/cachefiles/security.c`
- **Purpose:** Establishes and refines credentials/security context used for kernel-side cache access.
- **Important symbols:** `cachefiles_get_security_ID()`, `cachefiles_determine_cache_security()`, internal `cachefiles_check_cache_dir()`.
- **Dependencies:** kernel creds API, LSM hooks (`set_security_override`, `set_create_files_as`, inode create/mkdir checks).
- **Integration role:** Startup security bootstrap. First creates `cache->cache_cred`, then switches create context to match the cache root directory before VFS object creation begins.
- **Risks:** Security override state must always be restored correctly; error paths deliberately preserve/restore active creds in a specific order.
- **Study notes:** Pair this with `cachefiles_begin_secure()/end_secure()` in `internal.h` and the startup flow in `cache.c`.

## `sources/bpf-next/fs/cachefiles/volume.c`
- **Purpose:** Manages per-volume cache directories and fanout directories.
- **Important symbols:** `cachefiles_acquire_volume()`, `cachefiles_free_volume()`, `cachefiles_withdraw_volume()`, internal `__cachefiles_free_volume()`.
- **Dependencies:** FS-Cache volumes, directory helpers, volume xattr helpers, secure credential override.
- **Integration role:** Maps an FS-Cache volume to an on-disk directory `I<key>` plus 256 `@xx` fanout subdirectories, then links it into `cache->volumes`.
- **Risks:** Creation path retries on stale volume xattrs by burying and recreating the directory. Fanout creation is all-or-nothing; partial failures require cleanup of already pinned directories.
- **Study notes:** This file explains the physical namespace shape used later by object lookup in `namei.c`.

## `sources/bpf-next/fs/cachefiles/xattr.c`
- **Purpose:** Stores and verifies cache coherency metadata for objects and volumes using xattrs.
- **Important symbols:** on-disk structs `cachefiles_xattr`, `cachefiles_vol_xattr`; `cachefiles_set_object_xattr()`, `cachefiles_check_auxdata()`, `cachefiles_remove_object_xattr()`, `cachefiles_prepare_to_write()`, `cachefiles_set_volume_xattr()`, `cachefiles_check_volume_xattr()`.
- **Dependencies:** VFS xattr APIs, FS-Cache cookie aux/coherency data, mount write helpers, error injection.
- **Integration role:** Primary coherency mechanism. Object xattrs encode object size, content state, and aux data; volume xattrs encode volume coherency data. Lookup/open paths validate these before reusing existing cache content.
- **Risks:** A mismatch returns `-ESTALE`, forcing replacement. Dirty-content handling is only warned as `TODO: Begin conflict resolution`, so recovery semantics for `CACHEFILES_CONTENT_DIRTY` are intentionally incomplete here.
- **Study notes:** Read alongside `interface.c` and `namei.c` to see when xattrs are set, checked, removed, and used to decide staleness.

## `sources/bpf-next/fs/ceph/Kconfig`
- **Purpose:** Build-time options for CephFS and optional features.
- **Important symbols/config:** `CEPH_FS` main filesystem option; `CEPH_FSCACHE` enables persistent read-only local caching through FS-Cache; `CEPH_FS_POSIX_ACL` enables POSIX ACL support; `CEPH_FS_SECURITY_LABEL` enables security label xattrs.
- **Dependencies:** `CEPH_FS` depends on `INET`; selects `CEPH_LIB`, `NETFS_SUPPORT`, and optionally `FS_ENCRYPTION_ALGS`. `CEPH_FSCACHE` requires compatible built-in/module pairing with `FSCACHE`.
- **Integration role:** Controls whether Ceph builds its cache integration object (`cache.o`) and ACL code (`acl.o`), directly tying Ceph to the cachefiles/netfs stack above.
- **Risks:** `CEPH_FSCACHE` dependency expression is precise; mixed built-in/module combinations are constrained.
- **Study notes:** Cross-check with `fs/ceph/Makefile` and `acl.c` for concrete feature surfaces.

## `sources/bpf-next/fs/ceph/Makefile`
- **Purpose:** Object list for the CephFS module.
- **Important symbols/config:** Base CephFS objects plus conditional `cache.o`, `acl.o`, and `crypto.o`.
- **Dependencies:** `CONFIG_CEPH_FSCACHE`, `CONFIG_CEPH_FS_POSIX_ACL`, `CONFIG_FS_ENCRYPTION`.
- **Integration role:** Confirms that cache support is a separate compilation unit and ACL support is optional rather than built into core inode handling.
- **Risks:** None in logic; useful as a subsystem map.
- **Study notes:** The presence of `cache.o` plus `NETFS_SUPPORT` indicates Ceph participates in the same FS-Cache/netfs framework consumed by CacheFiles.

## `sources/bpf-next/fs/ceph/acl.c`
- **Purpose:** POSIX ACL get/set and ACL initialization logic for CephFS.
- **Important symbols:** `ceph_set_cached_acl()`, `ceph_get_acl()`, `ceph_set_acl()`, `ceph_pre_init_acls()`, `ceph_init_inode_acls()`.
- **Dependencies:** Ceph xattr/setattr helpers (`__ceph_getxattr`, `__ceph_setxattr`, `__ceph_setattr`), POSIX ACL conversion helpers, Ceph inode caps/locking, pagelist encoding for create-time ACL payloads.
- **Integration role:** Bridges Ceph metadata operations with Linux VFS ACL caching. It caches ACLs only when `CEPH_CAP_XATTR_SHARED` is issued, serializes ACL xattrs for create requests, and updates inode mode when access ACL semantics require it.
- **Risks:** `ceph_get_acl()` retries `-ERANGE` up to 10 times due to dynamic xattr sizing. `ceph_set_acl()` may modify mode before setting xattr and attempts rollback on xattr failure. Snapshot inodes reject ACL changes with `-EROFS`.
- **Study notes:** Pay attention to the distinction between runtime ACL fetch/set and create-time pre-initialization via `ceph_pre_init_acls()`, which packages both access and default ACLs into a Ceph pagelist.
