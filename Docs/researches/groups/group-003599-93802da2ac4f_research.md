## `sources/bpf-next/fs/jffs2/xattr.c`
- Purpose: implements JFFS2 extended-attribute storage, lookup, mutation, mount-time reconstruction, and GC. Core objects are `jffs2_xattr_datum` (deduplicated name/value payload), `jffs2_xattr_ref` (inode-to-datum link), and helpers such as `load_xattr_datum()`, `save_xattr_datum()`, `create_xattr_datum()`, `create_xattr_ref()`, `jffs2_build_xattr_subsystem()`, `jffs2_listxattr()`, `do_jffs2_getxattr()`, `do_jffs2_setxattr()`, and the GC entry points.
- Dependencies/integration/risk: tightly coupled to raw flash node formats (`jffs2_raw_xattr`, `jffs2_raw_xref`), node refs, CRC validation, reservation/write paths, inode caches, and `xattr_handler` dispatch. Concurrency is split between `xattr_sem` and `erase_completion_lock`; many helpers require a specific lock state and use list mutation plus refcounting, so ordering bugs, retry-path mistakes, or corruption handling (`JFFS2_XATTR_IS_CORRUPTED`, `JFFS2_XFLAGS_INVALID/DEAD`) are the main study risks.

## `sources/bpf-next/fs/jffs2/xattr.h`
- Purpose: public xattr subsystem declarations and data layout for JFFS2. Important symbols are datum/ref flags (`JFFS2_XFLAGS_*`), `struct jffs2_xattr_datum`, `struct jffs2_xattr_ref`, `XREF_DELETE_MARKER`, and the CONFIG-gated API surface for init/build/GC/get/set/list operations.
- Dependencies/integration/risk: bridges the subsystem into the rest of JFFS2 via forward declarations and `xattr_handler` exports, while compiling to no-op macros when `CONFIG_JFFS2_FS_XATTR` is off. Study note: the union fields in `jffs2_xattr_ref` intentionally change meaning between scan/build time and steady state, which is easy to misuse.

## `sources/bpf-next/fs/jffs2/xattr_trusted.c`
- Purpose: defines the trusted-xattr handler wrapper for JFFS2. `jffs2_trusted_getxattr()` and `jffs2_trusted_setxattr()` just bind `JFFS2_XPREFIX_TRUSTED` to the generic core, and `jffs2_trusted_listxattr()` gates visibility with `capable(CAP_SYS_ADMIN)`.
- Dependencies/integration/risk: integrates through `const struct xattr_handler jffs2_trusted_xattr_handler` with `XATTR_TRUSTED_PREFIX`. Risk is minimal here; correctness mostly depends on the shared core in `xattr.c` and kernel capability semantics.

## `sources/bpf-next/fs/jffs2/xattr_user.c`
- Purpose: defines the user-xattr handler wrapper for JFFS2. `jffs2_user_getxattr()` and `jffs2_user_setxattr()` forward to the generic implementation with `JFFS2_XPREFIX_USER`.
- Dependencies/integration/risk: exported as `jffs2_user_xattr_handler` with `XATTR_USER_PREFIX` and no custom list filter. The file is intentionally thin; study the core set/get/list behavior in `xattr.c` for real semantics and error cases.

## `sources/bpf-next/fs/jfs/Kconfig`
- Purpose: Kconfig surface for JFS. `JFS_FS` selects core dependencies (`BUFFER_HEAD`, `NLS`, `CRC32`, `LEGACY_DIRECT_IO`), while `JFS_POSIX_ACL`, `JFS_SECURITY`, `JFS_DEBUG`, and `JFS_STATISTICS` enable ACLs, security-label xattrs, debug logging, and `/proc` statistics.
- Dependencies/integration/risk: these symbols directly control compilation paths seen in headers and ops tables. Study note: ACL/security/debug behavior in the source is heavily CONFIG-dependent, so reading code without the Kconfig switches in mind can misrepresent reachable paths.

## `sources/bpf-next/fs/jfs/Makefile`
- Purpose: build manifest for the JFS module. `jfs.o` is assembled from the listed core translation units, with `acl.o` added only under `CONFIG_JFS_POSIX_ACL`.
- Dependencies/integration/risk: this file shows the subsystem decomposition; notably `xattr.o` is always part of `jfs-y`, while ACL support is optional. Useful study note for link-time ownership: file/inode/ioctl/resize/xattr are all peers in the main module, not separate submodules.

## `sources/bpf-next/fs/jfs/acl.c`
- Purpose: POSIX ACL support on top of JFS extended attributes. Key entry points are `jfs_get_acl()`, `jfs_set_acl()`, `jfs_init_acl()`, and internal `__jfs_set_acl()`, which convert between ACL objects and xattr payloads using `posix_acl_{from,to}_xattr`.
- Dependencies/integration/risk: depends on `__jfs_getxattr/__jfs_setxattr`, transaction APIs (`txBegin`, `txCommit`, `txEnd`), inode `commit_mutex`, and VFS ACL helpers like `posix_acl_update_mode`/`posix_acl_create`. Main risks are transaction/locking discipline and correct mode synchronization for access ACL updates.

## `sources/bpf-next/fs/jfs/file.c`
- Purpose: regular-file inode/file operations for JFS. Important functions are `jfs_fsync()`, `jfs_open()`, `jfs_release()`, and `jfs_setattr()`, plus the exported `jfs_file_inode_operations` and `jfs_file_operations`.
- Dependencies/integration/risk: integrates quota, ACL/xattr hooks, journal commit (`jfs_commit_inode`, `jfs_flush_journal`), truncation, and active allocation-group accounting via `ji->active_ag`. Study note: the AG tracking in open/release feeds block allocator heuristics in `jfs_dmap.c`; missed cleanup would distort placement decisions.

## `sources/bpf-next/fs/jfs/inode.c`
- Purpose: inode instantiation, writeback, eviction, block mapping, and truncate path. Major symbols are `jfs_iget()`, `jfs_commit_inode()`, `jfs_write_inode()`, `jfs_evict_inode()`, `jfs_get_block()`, `jfs_aops`, `jfs_truncate_nolock()`, and `jfs_truncate()`.
- Dependencies/integration/risk: this file is a central VFS bridge, wiring inode types to ops tables, calling extent/tree code (`xtLookup`, `extAlloc`, `xtTruncate`), transactions, quota, and pagecache helpers. Risks cluster around locking (`commit_mutex`, `IWRITE/IREAD_LOCK`), negative-size/corrupt symlink defense, and partial-write rollback via `jfs_write_failed()`.

## `sources/bpf-next/fs/jfs/ioctl.c`
- Purpose: JFS ioctl and file-attribute translation layer. Important pieces are the `jfs_map[]` flag table, `jfs_fileattr_get()`, `jfs_fileattr_set()`, and `jfs_ioctl()` with `FITRIM` handling.
- Dependencies/integration/risk: bridges JFS on-disk `mode2` flags to generic FS_* flags, updates inode flags/ctime/dirty state, and routes trim requests to `jfs_ioc_trim()`. Risks are mostly permission/policy related: special files reject fileattr ops, quota files are protected, and `FITRIM` is CAP_SYS_ADMIN-only and device-capability checked.

## `sources/bpf-next/fs/jfs/jfs_acl.h`
- Purpose: small ACL interface header. It exposes `jfs_get_acl`, `jfs_set_acl`, and `jfs_init_acl` when `CONFIG_JFS_POSIX_ACL` is enabled, otherwise only a stub `jfs_init_acl()` returning 0.
- Dependencies/integration/risk: integrates CONFIG gating into callers without forcing `#ifdef`s everywhere. Study note: only `jfs_init_acl` is stubbed here; callers for get/set must be conditionally wired elsewhere, which matches the ops table in `file.c`.

## `sources/bpf-next/fs/jfs/jfs_btree.h`
- Purpose: shared B+-tree macros/stack types for JFS tree code. Important symbols are tree/page flags (`BT_ROOT`, `BT_LEAF`, etc.), metapage access macros (`BT_GETPAGE`, `BT_MARK_DIRTY`, `BT_PUTPAGE`), and traversal helpers (`struct btframe`, `struct btstack`, `BT_PUSH/POP/GETSEARCH`).
- Dependencies/integration/risk: depends on metapage infrastructure, `JFS_IP(IP)->ROOT`, and external constants like `MAXTREEHEIGHT`. Risk is macro-heavy control flow and implicit side effects; this header is compact but semantically dense, so it is worth studying with a caller open.

## `sources/bpf-next/fs/jfs/jfs_debug.c`
- Purpose: `/proc/fs/jfs` initialization and optional debug control endpoints. Under `CONFIG_JFS_DEBUG`, it exposes a writable `loglevel` proc file; under `CONFIG_JFS_STATISTICS`, it registers statistic views.
- Dependencies/integration/risk: only compiled when `PROC_FS_JFS` is defined in the header, and relies on procfs/seq_file helpers plus external show functions. Risks are low; this file is operational plumbing for observability rather than filesystem logic.

## `sources/bpf-next/fs/jfs/jfs_debug.h`
- Purpose: debug/statistics macro layer for JFS. It defines `assert`, `ASSERT`, loglevel constants, the `jfs_info/debug/warn/err` printk wrappers, optional proc init/cleanup declarations, and statistics macros like `INCREMENT`/`HIGHWATERMARK`.
- Dependencies/integration/risk: behavior changes sharply with `CONFIG_JFS_DEBUG` and `CONFIG_JFS_STATISTICS`; with debug off, the logging macros compile away. Study note: this header is important for understanding which apparent logging/assertion side effects are actually present in a given build.

## `sources/bpf-next/fs/jfs/jfs_dinode.h`
- Purpose: on-disk inode schema for JFS. `struct dinode` lays out the 512-byte disk inode, including base POSIX metadata, ACL/EA descriptors, directory table/dtree root overlays, xtree root, inline special-file data, fast symlink area, and inline EA storage.
- Dependencies/integration/risk: this is ABI-critical on-disk format definition; macros like `di_xtroot`, `di_fastsymlink`, `INLINEEA`, and `JFS_*_FL` map C accessors onto union overlays and mode bits. Main risk is layout sensitivity: any misunderstanding of aliasing or field reuse can corrupt disk interpretation.

## `sources/bpf-next/fs/jfs/jfs_discard.c`
- Purpose: discard/TRIM support for JFS. `jfs_issue_discard()` issues block discard requests, and `jfs_ioc_trim()` validates a `fstrim_range`, converts byte ranges to filesystem blocks, and trims free extents AG by AG via `dbDiscardAG()`.
- Dependencies/integration/risk: depends on block-layer discard helpers, superblock/block-size geometry, the bmap allocator, and `s_umount` for serialization. Study note: the trim path reports actual trimmed length back through `range->len`, and validity checks are based on AG size, map size, and minimum extent size.

## `sources/bpf-next/fs/jfs/jfs_discard.h`
- Purpose: discard support declarations. It exposes `jfs_issue_discard()` and `jfs_ioc_trim()`.
- Dependencies/integration/risk: thin interface used by ioctl and allocator code. No logic here; the main value is showing the discard API boundary inside JFS.

## `sources/bpf-next/fs/jfs/jfs_dmap.c`
- Purpose: core JFS block allocation map implementation: mount/unmount/sync, allocate/free/reallocate, allocation-group policy, persistent-map updates, filesystem growth, and discard enumeration. Key structures are `dmap`, `dmapctl`, and `bmap`; key algorithms include `dbAlloc*`, `dbFree*`, `dbAdjCtl`, `dbSplit`, `dbJoin`, `dbFindLeaf`, and the mount-time integrity helper `check_dmapctl()`.
- Dependencies/integration/risk: tightly coupled to metapages, transaction logging, inode locks, superblock geometry, discard support, and the summary-tree/buddy encoding defined in `jfs_dmap.h`. This is high-risk code: it mixes on-disk metadata mutation, recursive tree maintenance, lock ordering (`IREAD/IWRITE_LOCK` then `BMAP_LOCK`), error rollback, and corruption detection; study it by following one path end-to-end (for example `dbAlloc()` -> `dbAllocAG/Any` -> `dbAllocCtl/Dmap` -> `dbAdjCtl`).

## `sources/bpf-next/fs/jfs/jfs_dmap.h`
- Purpose: declarations, constants, macros, and on-disk/in-memory types for the JFS block allocation map. Important symbols include layout constants (`TREESIZE`, `BPERDMAP`, `LPERCTL`, `MAXAG`), address-conversion macros (`BLKTODMAP`, `BLKTOL0/L1`, `BLKTOAG`), tree math helpers (`TREEMAX`, `BUDSIZE`, `BLKTOCTLLEAF`), and the struct definitions for `dmaptree`, `dmap`, `dmapctl`, `dbmap_disk`, and `bmap`.
- Dependencies/integration/risk: this header encodes the allocator’s geometry and on-disk ABI, and many `.c` algorithms assume these constants are exact. Study note: most of the complexity in `jfs_dmap.c` is only readable once these translation macros and tree-size relationships are understood first.
