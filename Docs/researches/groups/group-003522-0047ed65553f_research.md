## `sources/bpf-next/drivers/xen/xenbus/xenbus_xs.c`
- Purpose: kernel-side Xenstore client for request/reply, transactions, directory/value ops, and watch delivery. Key state is the suspend gate (`xs_state_lock`, `xs_state_users`, `xs_suspend_active`, `xs_request_id`), watch registries (`watches`, `watch_events`, `xs_watch_rwsem`), and the xenwatch kthread.
- Dependencies/integration: builds on xenbus comms globals from `xenbus.h` (`xb_*` lists/mutexes/waitqs, `xb_init_comms`, `xenbus_dev_queue_reply`), Xenstore protocol types (`xsd_sockmsg`, `XS_*`), and reboot/suspend hooks. Risks/study notes: transaction accounting in `xs_request_enter/exit()` is subtle; suspend/resume intentionally blocks new requests and replays watches; reply/error handling relies on state transitions and memory barriers, so this file is central to Xen shutdown/suspend correctness.

## `sources/bpf-next/drivers/xen/xenfs/Makefile`
- Purpose: builds `xenfs.o` from `super.o`, with Dom0-only `xenstored.o` and optional `xensyms.o` gated by `CONFIG_XEN_DOM0` / `CONFIG_XEN_SYMS`.
- Dependencies/integration: `CONFIG_XENFS` is the top-level switch; object composition shows the filesystem is a thin shell exposing Xen control files, with extra interfaces only in privileged builds. Study note: manifest order here mirrors runtime surface area.

## `sources/bpf-next/drivers/xen/xenfs/super.c`
- Purpose: registers the `xenfs` pseudo-filesystem and populates its root with small control files via `simple_fill_super()`. Important file tables are `xenfs_files` for guests and `xenfs_init_files` for the initial domain.
- Dependencies/integration: depends on `xen_xenbus_fops`, `xen_privcmd_fops`, and Dom0-only `xsd_*` / `xensyms_ops`; registration is skipped unless `xen_domain()` is true. Risks/study notes: surface area changes by domain role, so Dom0 mounts expose hypervisor-sensitive endpoints not present for ordinary guests.

## `sources/bpf-next/drivers/xen/xenfs/xenfs.h`
- Purpose: tiny internal header exporting file-operation tables for Xenstore KVA/port and optional `xensyms`.
- Dependencies/integration: consumed by `super.c`, implemented by `xenstored.c` and `xensyms.c`. Study note: this header defines the internal contract for xenfs root entries.

## `sources/bpf-next/drivers/xen/xenfs/xenstored.c`
- Purpose: implements Dom0 xenfs files exposing Xenstore shared-memory address (`xsd_kva`) and event channel port (`xsd_port`), including an mmap path for the shared page.
- Dependencies/integration: reads global Xenstore connection symbols `xen_store_interface` and `xen_store_evtchn`; `xsd_kva_mmap()` maps the underlying PFN into userspace with `remap_pfn_range()`. Risks/study notes: this is privileged plumbing; exposing KVA/evtchn is inherently ABI-sensitive and only suitable for initial-domain tooling.

## `sources/bpf-next/drivers/xen/xenfs/xensyms.c`
- Purpose: seq_file interface that streams hypervisor symbols by repeatedly issuing `XENPF_get_symbol` platform ops and resizing the name buffer when Xen reports a longer symbol name.
- Dependencies/integration: depends on Xen platform hypercalls and is wired into xenfs as `xensyms`. Risks/study notes: iteration state lives in `struct xensyms`; the retry-on-long-name logic is important because the hypervisor’s symbol-name size is not fixed to the local constant.

## `sources/bpf-next/drivers/xen/xlate_mmu.c`
- Purpose: common MMU helpers for auto-translated Xen guests: remap foreign GFNs into a VMA, unmap them, allocate/map ballooned pages, and remap kernel pages into userspace.
- Dependencies/integration: uses Xen memory hypercalls (`XENMEM_add_to_physmap_range`, `XENMEM_remove_from_physmap`), Xen PFN/GFN translation helpers, balloon allocator APIs, and `apply_to_page_range()`. Risks/study notes: `remap_pte_fn()` updates per-GFN error slots even when the batched hypercall returns partial failure; callers must inspect `err_ptr`, not just the return count.

## `sources/bpf-next/drivers/zorro/Kconfig`
- Purpose: defines `CONFIG_ZORRO_NAMES`, an optional built-in device-name database for Zorro devices.
- Dependencies/integration: depends on `ZORRO`; help text notes the database inflates image size but is freed after boot. Study note: this option only affects user-facing naming, not core bus enumeration.

## `sources/bpf-next/drivers/zorro/Makefile`
- Purpose: builds Zorro bus support, optional procfs support, and optional generated device-name tables.
- Dependencies/integration: `names.o` depends on generated `devlist.h`, which is produced by host tool `gen-devlist` from `zorro.ids`. Study note: this is a classic kernel host-build pipeline where build-time data generation feeds init-time tables.

## `sources/bpf-next/drivers/zorro/gen-devlist.c`
- Purpose: host utility that parses `zorro.ids` and emits macro-based `devlist.h` for manufacturer/product string tables.
- Dependencies/integration: used only at build time by the Zorro Makefile; enforces `MAX_NAME_SIZE` and a strict line format, escaping quotes through `pq()`. Risks/study notes: parsing is intentionally brittle and will fail the build on malformed input; name shortening only strips bracketed suffixes before rejecting overlong entries.

## `sources/bpf-next/drivers/zorro/names.c`
- Purpose: constructs manufacturer/product lookup tables from generated `devlist.h` and assigns human-readable names to `struct zorro_dev`.
- Dependencies/integration: multiple macro re-inclusions of `devlist.h` place strings and tables in `__initdata`, then `zorro_name_device()` decorates devices during early enumeration. Risks/study notes: product instances track a mutable `seen` count to append `(#n)` suffixes, so naming is order-dependent during probe.

## `sources/bpf-next/drivers/zorro/proc.c`
- Purpose: procfs interface for Zorro bus enumeration and per-slot raw `ConfigDev` exposure under `/proc/bus/zorro`.
- Dependencies/integration: depends on global Zorro arrays (`zorro_autocon`, `zorro_num_autocon`) and is only installed on Amiga systems with Zorro hardware. Risks/study notes: the binary per-device read path synthesizes a big-endian `ConfigDev`; proc entry size is set to `sizeof(struct zorro_dev)` even though readback returns `struct ConfigDev`, which is worth verifying against proc consumers.

## `sources/bpf-next/drivers/zorro/zorro-driver.c`
- Purpose: bus/driver glue for Zorro devices: ID matching, driver registration, core probe/remove dispatch, and uevent generation.
- Dependencies/integration: exports `zorro_register_driver()`, `zorro_unregister_driver()`, and `zorro_bus_type`; integrates with the generic driver core through `driver_register()` / `bus_register()`. Study note: modalias and slot metadata are published in `zorro_uevent()`, which is the key path for module autoloading.

## `sources/bpf-next/drivers/zorro/zorro-sysfs.c`
- Purpose: sysfs attribute layer for Zorro devices, exposing scalar attributes (`id`, `type`, `serial`, resource fields, `modalias`) and a binary `config` file.
- Dependencies/integration: attribute groups are attached through `zorro_bus_type.dev_groups` in `zorro-driver.c`. Risks/study notes: `config` reconstructs `struct ConfigDev` rather than dumping device memory, so it is an ABI-format compatibility shim.

## `sources/bpf-next/drivers/zorro/zorro.c`
- Purpose: core Zorro bus enumeration for Amiga: creates the bus device, materializes `struct zorro_dev` objects from firmware-supplied init records, registers resources, and marks free Zorro II RAM regions.
- Dependencies/integration: depends on platform probing (`amiga-zorro`), name decoration from `zorro_name_device()`, bus type from `zorro_bus_type`, and m68k memory inventory. Risks/study notes: probing includes a GVP product-ID quirk and resource-collision handling; free-RAM bitmap maintenance is early-boot policy, not generic resource management.

## `sources/bpf-next/drivers/zorro/zorro.h`
- Purpose: internal header exposing the Zorro bus type, optional naming hook, and sysfs attribute groups.
- Dependencies/integration: shared by core bus, driver, and sysfs code; `zorro_name_device()` becomes a no-op when `CONFIG_ZORRO_NAMES` is off. Study note: this header is the narrow internal seam between enumeration and presentation.

## `sources/bpf-next/fs/9p/Kconfig`
- Purpose: declares the 9P filesystem option plus optional FS-Cache, POSIX ACL, and security-label support.
- Dependencies/integration: `9P_FS` depends on `NET_9P` and selects `NETFS_SUPPORT`; ACL/security options widen VFS/xattr behavior. Study note: the ACL option is separate from the runtime `posixacl` mount flag, so support must exist at both build and mount time.

## `sources/bpf-next/fs/9p/Makefile`
- Purpose: builds the 9P filesystem from VFS, xattr, fid, and optional cache/ACL components.
- Dependencies/integration: `CONFIG_9P_FSCACHE` adds `cache.o`; `CONFIG_9P_FS_POSIX_ACL` adds `acl.o`. Study note: the split maps cleanly to protocol/core (`v9fs*.o`, `fid.o`) versus optional policy features.

## `sources/bpf-next/fs/9p/acl.c`
- Purpose: POSIX ACL plumbing for 9P2000.L/client-access mode: fetches ACL xattrs, caches them on inode instantiation, serves VFS get/set hooks, and updates ACLs on chmod/create.
- Dependencies/integration: depends on xattr helpers, fid lookup, VFS ACL helpers, and `v9fs_vfs_setattr_dotl()`. Risks/study notes: behavior intentionally changes with mount flags; only `access=client` plus `V9FS_POSIX_ACL` gets client-side cached ACL semantics, otherwise ACL operations pass through to server xattrs.

## `sources/bpf-next/fs/9p/acl.h`
- Purpose: ACL interface header with real declarations under `CONFIG_9P_FS_POSIX_ACL` and no-op/NULL fallbacks otherwise.
- Dependencies/integration: included by inode-dotl and core VFS code to compile out ACL support cleanly. Study note: the fallback macros wire inode-op slots to `NULL`, so feature detection is compile-time, not runtime.

## `sources/bpf-next/fs/9p/cache.c`
- Purpose: FS-Cache integration for 9P sessions and regular-file inodes.
- Dependencies/integration: acquires a volume cookie keyed by `dev_name` plus `cachetag`/`aname`, normalizes `/` to `;`, and acquires per-inode cookies keyed by qid path/version. Risks/study notes: cache namespace uniqueness matters; `-EBUSY` on volume acquisition is treated specially and disables caching for that session rather than failing the mount outright.

## `sources/bpf-next/fs/9p/cache.h`
- Purpose: declares FS-Cache helpers or compiles them out when `CONFIG_9P_FSCACHE` is disabled.
- Dependencies/integration: used by inode/session setup paths. Study note: there is no stub for `v9fs_cache_session_get_cookie()` because callers are already under `#ifdef CONFIG_9P_FSCACHE`.

## `sources/bpf-next/fs/9p/fid.c`
- Purpose: fid lifecycle and lookup layer: attaches fids to dentries/inodes, searches per-user/per-open lists, and constructs missing fids by walking from parent or root.
- Dependencies/integration: central dependency for almost every 9P VFS path; uses rename semaphore to stabilize multi-component walks during rename. Risks/study notes: dentry and inode cache linkage is lock-sensitive; `v9fs_fid_lookup_with_uid()` has the key semantic split between reusing cached fids and issuing new attaches/walks.

## `sources/bpf-next/fs/9p/fid.h`
- Purpose: public fid helpers, including parent lookup, cloning, and mode augmentation for cache policy.
- Dependencies/integration: consumed by file, inode, xattr, ACL, and address-space code. Study note: `v9fs_fid_add_modes()` is where mount cache flags and open flags are collapsed into 9P per-fid cache behavior (`P9L_DIRECT`, `P9L_NOWRITECACHE`).

## `sources/bpf-next/fs/9p/v9fs.c`
- Purpose: top-level 9P module/session logic: mount-option parsing, session creation/teardown, sysfs exposure, inode cache management, and filesystem registration.
- Dependencies/integration: sits above the 9P client/transport layer and below `vfs_super.c`; `v9fs_param_spec` defines the fs_context ABI, and `v9fs_session_init()` finalizes protocol/access/cache semantics. Risks/study notes: runtime policy is heavily derived from protocol/version/access combinations; `Opt_privport` assigns `rdma_opts->port = true`, which looks suspicious versus the neighboring `privport` handling.

## `sources/bpf-next/fs/9p/v9fs.h`
- Purpose: primary shared definitions for 9P session flags, cache modes, `struct v9fs_session_info`, and `struct v9fs_inode`.
- Dependencies/integration: included across all 9P implementation files; also provides many small policy helpers (`v9fs_proto_dotl`, `v9fs_inode2v9ses`, inode-from-fid wrappers). Study note: flag layout is important because multiple code paths mask and reinterpret access/cache/ACL bits.

## `sources/bpf-next/fs/9p/v9fs_vfs.h`
- Purpose: shared VFS-facing declarations, constants, inode helpers, and request-operation exports.
- Dependencies/integration: binds together the split implementation files, especially netfs address-space ops and inode population/refresh logic. Study note: `v9fs_i_size_write()` contains the 32-bit locking nuance for safe `i_size` updates.

## `sources/bpf-next/fs/9p/vfs_addr.c`
- Purpose: netfs-backed address-space operations for 9P cached and uncached I/O, translating read/write subrequests into `p9_client_read()` / `p9_client_write()`.
- Dependencies/integration: plugs into `netfs_request_ops` and `address_space_operations`; relies on open/writeback fids from fid lists. Risks/study notes: writeback gets its fid lazily in `v9fs_begin_writeback()`; missing writable fids are treated as WARN-level logic failures.

## `sources/bpf-next/fs/9p/vfs_dentry.c`
- Purpose: dentry operations for cached and uncached 9P mounts, including release of associated fids and revalidation of cached metadata.
- Dependencies/integration: cached mode uses `d_revalidate`/`d_weak_revalidate` to refresh invalidated inodes through fid lookups; both dentry-op tables coordinate with `rename_sem` via unalias lock hooks. Risks/study notes: `d_fsdata` is treated as an hlist head of fids, so release semantics here are essential to avoiding fid leaks.

## `sources/bpf-next/fs/9p/vfs_dir.c`
- Purpose: directory iteration and release logic for legacy and dotl protocols.
- Dependencies/integration: uses per-fid `rdir` buffers, `p9_client_read()` for legacy directory streams, and `p9_client_readdir()` for dotl. Risks/study notes: readdir parsing is protocol-specific; `v9fs_dir_release()` also handles writeback flushes and FS-Cache cookie unuse, so it is more than a simple close path.

## `sources/bpf-next/fs/9p/vfs_file.c`
- Purpose: regular-file open/read/write/mmap/fsync/locking operations for 9P.
- Dependencies/integration: open path chooses between cloned fids and create-time fids, integrates FS-Cache, and switches between buffered netfs I/O and unbuffered/direct I/O based on per-fid mode bits. Risks/study notes: remote lock support is only fully implemented for dotl; writeback mounts may reopen write-only files as read-write to satisfy cache coherency.

## `sources/bpf-next/fs/9p/vfs_inode.c`
- Purpose: non-dotl inode operations and inode construction: mode conversion, qid-based iget, create/unlink/rename/setattr/getattr, symlink/mknod/link helpers, and stat-to-inode refresh.
- Dependencies/integration: ties VFS inode methods to `p9_client_*` requests and to fid/xattr/ACL subsystems where applicable. Risks/study notes: many semantics differ by protocol flavor; legacy and `.u` paths emulate richer Unix objects through extension strings and `wstat`, which is a compatibility hotspot.

## `sources/bpf-next/fs/9p/vfs_inode_dotl.c`
- Purpose: 9P2000.L-specific inode operations using dotl attribute/open/create/link/symlink/mknod APIs and optional ACL propagation.
- Dependencies/integration: dotl inode population uses `p9_client_getattr_dotl()` and can cache ACLs on inode instantiation; VFS ops install xattr and ACL hooks unavailable in legacy mode. Risks/study notes: this is the richer Unix semantics path, but it still gates behavior on mount cache/access policy; create/mkdir/mknod all thread default ACL inheritance through `v9fs_acl_mode()`.

## `sources/bpf-next/fs/9p/vfs_super.c`
- Purpose: fs_context mount path, superblock setup, statfs/drop-inode/writeback policy, and unmount/session teardown for 9P.
- Dependencies/integration: allocates `v9fs_session_info`, initializes the session through `v9fs_session_init()`, builds the root inode from the attached fid, and selects cached vs noncached dentry ops. Risks/study notes: mount-time policy is concentrated here; noncached mounts force inode dropping to keep metadata fresh, while cached mounts retain dentries/inodes.

## `sources/bpf-next/fs/9p/xattr.c`
- Purpose: generic xattr transport for 9P, including direct fid-based get/set, dentry-based wrappers, listxattr, and VFS xattr handlers for user/trusted/security namespaces.
- Dependencies/integration: built on `p9_client_xattrwalk()` / `xattrcreate()` plus ordinary 9P read/write, and reused by ACL code. Risks/study notes: xattr read first walks to a synthetic attr fid, so size probing and `-ERANGE` behavior are explicit protocol work, not VFS defaults.

## `sources/bpf-next/fs/9p/xattr.h`
- Purpose: xattr interface header for 9P handlers and helper functions.
- Dependencies/integration: shared by xattr, ACL, and dotl inode code. Study note: the header exposes both fid-centric and dentry-centric APIs, reflecting the split between transport code and VFS hooks.

## `sources/bpf-next/fs/Kconfig`
- Purpose: top-level filesystem configuration menu, pulling in core FS feature toggles and per-filesystem Kconfig trees.
- Dependencies/integration: relevant here because it sources `fs/9p/Kconfig` and `fs/adfs/Kconfig`, and defines shared knobs like `FS_POSIX_ACL`, `FILE_LOCKING`, and `NETFS_SUPPORT` dependencies that 9P uses. Study note: many 9P behaviors in code map directly to symbols defined or selected here.

## `sources/bpf-next/fs/Makefile`
- Purpose: top-level filesystem build orchestration.
- Dependencies/integration: relevant entries are `obj-$(CONFIG_NETFS_SUPPORT) += netfs/`, `obj-$(CONFIG_9P_FS) += 9p/`, `obj-$(CONFIG_FS_POSIX_ACL) += posix_acl.o`, and `obj-$(CONFIG_ADFS_FS) += adfs/`. Study note: placement shows 9P is a netfs consumer layered atop common VFS and optional ACL infrastructure.

## `sources/bpf-next/fs/adfs/Kconfig`
- Purpose: declares ADFS support and optional experimental write support.
- Dependencies/integration: `ADFS_FS` depends on block devices and selects `BUFFER_HEAD`; `ADFS_FS_RW` is a separate risk-bearing switch consumed by write paths in directory/inode code. Study note: write support is explicitly marked dangerous, matching the runtime guards in `dir.c`.

## `sources/bpf-next/fs/adfs/Makefile`
- Purpose: builds the ADFS filesystem from directory format handlers, file/inode logic, map logic, and superblock code.
- Dependencies/integration: `adfs-objs` shows the format split (`dir_f.o`, `dir_fplus.o`) plus common layers. Study note: format-specific directory parsing is intentionally isolated from generic inode/map code.

## `sources/bpf-next/fs/adfs/adfs.h`
- Purpose: central ADFS internal header defining in-memory inode/superblock/directory structures, permission bits, object records, map helpers, and exported internal APIs.
- Dependencies/integration: all ADFS implementation files depend on it; `ADFS_SB()` and `ADFS_I()` are the key state accessors. Study note: `s_dir` in `struct adfs_sb_info` is the runtime dispatch point between F and F+ directory formats.

## `sources/bpf-next/fs/adfs/dir.c`
- Purpose: common directory support for ADFS: buffer management, copy helpers across block boundaries, locking, generic iteration, case-insensitive lookup, object-name fixups, and write-side update orchestration.
- Dependencies/integration: delegates actual on-disk format handling to `struct adfs_dir_ops`; exported dentry/file/inode ops use this layer for lookup and readdir. Risks/study notes: global `adfs_dir_rwsem` serializes directory access broadly; write paths can `bforget()` modified buffers on non-ENOENT failures to avoid persisting corrupt state.

## `sources/bpf-next/fs/adfs/dir_f.c`
- Purpose: parser/updater for fixed-size E/F-format ADFS directories.
- Dependencies/integration: implements the `adfs_dir_ops` vtable with record validation, checkbyte computation, entry iteration, entry update, and commit sequence/checkbyte maintenance. Risks/study notes: directory integrity depends on exact legacy layout rules (`Nick`/`Hugo`, tail/header mirrors, custom checkbyte); malformed entries are treated as corruption.

## `sources/bpf-next/fs/adfs/dir_f.h`
- Purpose: on-disk structure definitions for F-format directory headers, entries, and tails.
- Dependencies/integration: consumed by `dir_f.c`; packed layouts are ABI-critical because code copies them directly to/from disk buffers. Study note: `ADFS_NEWDIR_SIZE` and `ADFS_NUM_DIR_ENTRIES` drive bounds and iteration limits in the parser.

## `sources/bpf-next/fs/adfs/dir_fplus.c`
- Purpose: parser/updater for variable-size F+ (“bigdir”) ADFS directories.
- Dependencies/integration: implements `adfs_dir_ops` for big directories, validating header/tail fields, calculating offsets into name tables, iterating entries, and updating per-entry metadata. Risks/study notes: bounds checking is more complex than F-format because sizes, counts, and name storage are variable; validation explicitly guards against overflow and oversize directory images.

## `sources/bpf-next/fs/adfs/dir_fplus.h`
- Purpose: on-disk structure definitions and constants for ADFS F+ big directories.
- Dependencies/integration: used by `dir_fplus.c`; packed/aligned layouts define the binary format expected on media. Study note: `BIGDIRSTARTNAME` / `BIGDIRENDNAME` magic values are part of directory integrity validation, not just documentation.
