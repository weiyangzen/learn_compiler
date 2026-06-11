## `sources/bpf-next/fs/ocfs2/dlmglue.c`
- Purpose: core OCFS2 distributed lock manager glue. It defines lock resource lifecycle, AST/BAST/unlock callbacks, lock acquisition/release paths, downconvert handling, LVB packing/refresh, debugfs exposure, and DLM session startup/shutdown.
- Important symbols/configuration: `struct ocfs2_lock_res_ops` is the per-lock-type policy table; lock types are wired via static `*_lops` instances. `struct ocfs2_mask_waiter` implements wait-for-flag transitions. `lproto` registers `ocfs2_locking_ast`, `ocfs2_blocking_ast`, and `ocfs2_unlock_ast`. `LOCK_TYPE_REQUIRES_REFRESH` and `LOCK_TYPE_USES_LVB` control refresh/LVB behavior. `CONFIG_OCFS2_FS_STATS` and `CONFIG_DEBUG_LOCK_ALLOC` add stats and lockdep tracking.
- Dependencies: relies heavily on OCFS2 inode/super/file/quota/refcount types from `ocfs2.h` and related headers, DLM APIs like `ocfs2_dlm_lock()/unlock()`, cluster connection management, recovery hooks, metadata cache and extent map invalidation, VFS pagecache helpers, and debugfs/seq_file.
- Integration role: every higher-level OCFS2 lock wrapper in this subset (`rw`, `open`, inode metadata, dentry, flock, qinfo, orphan-scan, trimfs, refcount) funnels through `ocfs2_cluster_lock()` / `__ocfs2_cluster_unlock()`. `file.c`, `export.c`, quota, reflink/refcount, and recovery paths all depend on its correctness for cluster coherency.
- Risks and study notes: this file is race-heavy. Key invariants are encoded in flags like `OCFS2_LOCK_BUSY`, `PENDING`, `BLOCKED`, `QUEUED`, `UPCONVERT_FINISHING`, and `NEEDS_REFRESH`; the `l_pending_gen` commentary is essential to understand the cancel/downconvert race avoidance. The downconvert thread, cancel-convert flow, and refresh arbitration (`ocfs2_should_refresh_lock_res`) are the main areas to study for deadlocks, starvation, and stale-LVB bugs.

## `sources/bpf-next/fs/ocfs2/dlmglue.h`
- Purpose: public interface and data definitions for OCFS2 DLM glue.
- Important symbols/configuration: LVB wire formats are declared here: `ocfs2_meta_lvb`, `ocfs2_qinfo_lvb`, `ocfs2_orphan_scan_lvb`, `ocfs2_trim_fs_lvb`, with explicit version macros (`OCFS2_LVB_VERSION`, etc.). Lock-call flags such as `OCFS2_META_LOCK_NOQUEUE`, `OCFS2_LOCK_NONBLOCK`, and `OCFS2_META_LOCK_GETBH` shape runtime semantics.
- Dependencies: includes `dcache.h` and assumes core OCFS2 types (`ocfs2_super`, `ocfs2_lock_res`, `ocfs2_refcount_tree`, `ocfs2_mem_dqinfo`) are visible through wider include chains.
- Integration role: this is the contract consumed by callers such as `file.c`, `export.c`, quota, and other OCFS2 subsystems for lock resource initialization, inode/super/dentry/file locking, downconvert-thread wakeups, and debug object ownership.
- Risks and study notes: the header exposes many specialized entry points with subtle lock ordering expectations. The `_tracker` APIs are especially important because they are the explicit workaround for recursive cluster-locking deadlocks in VFS entry paths.

## `sources/bpf-next/fs/ocfs2/export.c`
- Purpose: NFS/exportfs integration for OCFS2, mapping between file handles and dentries/parents.
- Important symbols/configuration: `struct ocfs2_inode_handle` stores `(blkno, generation)`; `ocfs2_encode_fh()` emits either 3-word self handles or 6-word self+parent handles; `ocfs2_export_ops` binds `encode_fh`, `fh_to_dentry`, `fh_to_parent`, and `get_parent`.
- Dependencies: uses `ocfs2_nfs_sync_lock()` to synchronize against cluster-wide inode deletion, `ocfs2_test_inode_bit()` to verify allocator ownership, `ocfs2_iget()/ocfs2_ilookup()` for inode materialization, `ocfs2_inode_lock()` for parent lookup, and exportfs/VFS helpers like `d_obtain_alias()`.
- Integration role: this is the bridge that lets NFS reconstruct stable dentries from OCFS2’s on-disk inode identity while defending against stale file handles caused by clustered delete/reuse.
- Risks and study notes: stale-handle prevention depends on both allocator-bit checks and generation validation. The EX `nfs_sync` lock is a notable serialization point; understanding when it is required versus when in-memory inode lookup suffices is key for tracing export correctness and cluster delete races.

## `sources/bpf-next/fs/ocfs2/export.h`
- Purpose: minimal declaration header for OCFS2 export support.
- Important symbols/configuration: exports only `ocfs2_export_ops`.
- Dependencies: only includes `<linux/exportfs.h>`.
- Integration role: allows superblock setup code elsewhere to attach OCFS2’s `export_operations`.
- Risks and study notes: low complexity; the interesting behavior is entirely in `export.c`.

## `sources/bpf-next/fs/ocfs2/extent_map.c`
- Purpose: in-memory extent cache plus extent/hole lookup helpers for block mapping, fiemap, seek-hole/data, overwrite detection, and virtual block reads.
- Important symbols/configuration: the cache is intentionally tiny and LRU-like via `ocfs2_extent_map` / `ocfs2_extent_map_item`; `ocfs2_extent_map_insert_rec()` merges or overwrites entries; `ocfs2_get_clusters_nocache()` is the authoritative on-disk extent lookup; `ocfs2_fiemap()`, `ocfs2_overwrite_io()`, and `ocfs2_seek_data_hole_offset()` are major consumers.
- Dependencies: uses OCFS2 dinode/extent-tree readers (`ocfs2_find_leaf`, `ocfs2_read_extent_block`, `ocfs2_search_extent_list`), inode/block conversion helpers, inode lock + `ip_alloc_sem` conventions from `dlmglue.c`, and generic VFS/fiemap code.
- Integration role: this file is the mapping layer between logical file offsets/clusters and physical storage. `file.c` depends on it for writes, zeroing, fallocate/punch-hole, reflink/refcount checks, and read path block lookup.
- Risks and study notes: the cache only stores three entries (`OCFS2_MAX_EXTENT_MAP_ITEMS` in the header), so correctness matters more than sophistication. Watch the hole semantics: holes are returned by setting physical cluster/block to zero and optionally reporting length separately. Also note the deliberate dropping/reacquiring of `ip_alloc_sem` around `fiemap_fill_next_extent()` to avoid deadlock on page fault.

## `sources/bpf-next/fs/ocfs2/extent_map.h`
- Purpose: declarations for the extent cache and logical-to-physical mapping helpers.
- Important symbols/configuration: defines `struct ocfs2_extent_map_item`, `struct ocfs2_extent_map`, and the hard cache cap `OCFS2_MAX_EXTENT_MAP_ITEMS 3`. Exposes helpers for cluster lookup, fiemap, seek-hole/data, xattr extent lookup, and virtual block IO.
- Dependencies: assumes OCFS2 extent and caching types from broader headers; no standalone include protection beyond its own guard.
- Integration role: consumed by `file.c` and other OCFS2 code that needs extent-aware IO or metadata traversal.
- Risks and study notes: the inline `ocfs2_read_virt_block()` still uses `printk()` on null `bh`, which is a small sign this header exposes low-level, non-abstracted primitives rather than a polished API.

## `sources/bpf-next/fs/ocfs2/file.c`
- Purpose: primary file/dir VFS operations implementation: open/release, read/write iterators, sync, setattr/getattr/permission, truncate/extend/zeroing, fallocate/punch-hole, remap/reflink, and llseek/seek-hole/data.
- Important symbols/configuration: `struct ocfs2_file_private` allocation is initialized in `ocfs2_init_file_private()` and carries the flock lock resource. `ocfs2_setattr()` is the central metadata-change path. `ocfs2_prepare_inode_for_write()` coordinates cluster locks, `ip_alloc_sem`, suid/sgid stripping, and CoW for refcounted extents. File op tables are split into plock and no-plock variants (`ocfs2_fops`, `ocfs2_fops_no_plocks`, etc.).
- Dependencies: depends on nearly every local subsystem shown here: DLM glue, extent mapping, journal, allocators, reflink/refcount, ACL/quota, mmap/aops, ioctl/locks, and generic VFS helpers. It also respects OCFS2 mount/emergency/coherency modes.
- Integration role: this is the main boundary between VFS and OCFS2 cluster-aware semantics. It translates Linux file operations into the correct combination of cluster RW locks, inode locks, allocation semaphore usage, journal transactions, and pagecache invalidation.
- Risks and study notes: lock ordering is the main challenge. Common sequences are `inode_lock` -> cluster `rw_lock` -> cluster inode lock -> `ip_alloc_sem`, with special recursive-lock avoidance through `ocfs2_inode_lock_tracker()`. The write path distinguishes buffered vs direct IO, full vs buffered coherency, and NOWAIT behavior; those branches are worth tracing carefully because they decide when locks may be dropped asynchronously via DIO completion.

## `sources/bpf-next/fs/ocfs2/file.h`
- Purpose: declarations for file/inode VFS helpers and the per-open `ocfs2_file_private`.
- Important symbols/configuration: `struct ocfs2_file_private` contains directory seek cookie, back-pointer to `struct file`, a mutex, and the flock lock resource. Prototypes cover size updates, truncate/extend/zero helpers, setattr/getattr/permission, range punching, and refcount-range checks.
- Dependencies: assumes OCFS2 core types, journaling `handle_t`, alloc contexts, and VFS types are available through caller includes.
- Integration role: shared interface between `file.c` and other OCFS2 modules that need file-private state or size/allocation mutation helpers.
- Risks and study notes: the presence of many externally visible mutation helpers shows that size/allocation updates are not confined to one call path; callers need to match the expected locking/transaction context carefully.

## `sources/bpf-next/fs/ocfs2/filecheck.c`
- Purpose: implements “online file check” control/reporting via sysfs, maintaining a bounded queue of inode-check/fix requests and storing their results.
- Important symbols/configuration: `ocfs2_filecheck_errs[]` maps internal result codes to strings; `struct ocfs2_filecheck_entry` tracks inode, operation type, completion, and status; `ocfs2_filecheck_attr_chk/fix/set` expose three sysfs files under a dedicated `kobject`; bounds are enforced through `OCFS2_FILECHECK_MINSIZE/MAXSIZE`.
- Dependencies: uses sysfs/kobject infrastructure, `ocfs2_iget()` with flags `OCFS2_FI_FLAG_FILECHECK_CHK/FIX`, and OCFS2 superblock-owned `osb_fc_ent`.
- Integration role: this is an administrative/debugging interface, not a hot-path IO component. It lets userspace trigger inode-level validation/repair-like checks through the inode instantiation path and inspect accumulated results.
- Risks and study notes: processing is synchronous in `store()` after queue insertion, so “queue” here is more of a bounded history plus duplicate suppression than a worker-based async engine. The list is protected by `fc_lock`, but work execution occurs after dropping it; that keeps locking simple at the cost of possible long sysfs write latency.

## `sources/bpf-next/fs/ocfs2/filecheck.h`
- Purpose: public definitions for online file-check infrastructure.
- Important symbols/configuration: enumerates file-check result codes (`OCFS2_FILECHECK_ERR_*`), queue bounds (`OCFS2_FILECHECK_MAXSIZE`, `MINSIZE`), operation types (`CHK`, `FIX`, `SET`), and the per-superblock sysfs container `struct ocfs2_filecheck_sysfs_entry`.
- Dependencies: basic Linux types/list/completion/kobject usage through transitive includes.
- Integration role: consumed by mount/superblock lifecycle code and `filecheck.c`.
- Risks and study notes: result codes are ABI-like from the sysfs user’s perspective because they are rendered as strings and stored in the in-memory history list.

## `sources/bpf-next/fs/ocfs2/heartbeat.c`
- Purpose: minimal node-heartbeat bookkeeping for cluster membership and recovery triggering.
- Important symbols/configuration: `ocfs2_init_node_maps()` initializes `osb->node_map_lock` and the recovering-orphan-dir bitmap. `ocfs2_do_node_down()` is the cluster callback that starts recovery with `ocfs2_recovery_thread()`. Bit operations are wrapped by `ocfs2_node_map_set_bit/clear_bit/test_bit`.
- Dependencies: uses Linux bitmap helpers and OCFS2 recovery/journal infrastructure through `ocfs2_recovery_thread()` and `ocfs2_super`.
- Integration role: provides the local node-map primitives and the cluster “node down” entry point used by DLM/cluster connection setup in `dlmglue.c`.
- Risks and study notes: behavior is intentionally small but important. `ocfs2_do_node_down()` explicitly ignores notifications before `osb->cconn` is ready, relying on later slot checks; that deferred handling is a correctness assumption worth keeping in mind when studying mount-time recovery windows.

## `sources/bpf-next/fs/ocfs2/heartbeat.h`
- Purpose: declarations for heartbeat/node-map helpers.
- Important symbols/configuration: exports node-map init, node-down callback, and bit set/clear/test helpers.
- Dependencies: depends on `struct ocfs2_super` and `struct ocfs2_node_map` from wider OCFS2 headers.
- Integration role: lightweight API used by cluster/recovery code to track live and recovering nodes.
- Risks and study notes: no logic here; semantics come from `heartbeat.c` and from how callers interpret each bitmap.
