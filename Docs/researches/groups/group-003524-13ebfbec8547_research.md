## `sources/bpf-next/fs/afs/dir.c`
- **Purpose:** Main AFS directory implementation: VFS hooks for lookup/create/unlink/link/symlink/mkdir/rmdir/rename, directory iteration, dentry revalidation, and single-blob directory/symlink reads.
- **Key symbols:** `afs_dir_file_operations`, `afs_dir_inode_operations`, `afs_fs_dentry_operations`, `afs_read_dir()`, `afs_dir_iterate_block()`, `afs_do_lookup()`, `afs_lookup_atsys()`, `afs_single_writepages()`. `dentry->d_fsdata` is used as a cached directory data-version marker.
- **Dependencies/integration:** Heavily coupled to `inode.c` vnode state, `dir_search.c` hashed lookup, `dir_edit.c` local cache mutation, `dir_silly.c` unlink/rename corner cases, `fs_operation.c` operation lifecycle, and RPC stubs such as `afs_fs_inline_bulk_status()` / `afs_fs_fetch_status()`.
- **Risks/study notes:** Directory content is treated as an atomic download guarded by `validate_lock`; many paths retry on `-ESTALE`. Readdir/lookup overload `dir_emit()` `dtype` to pass AFS uniquifiers into lookup actors, so directory iteration logic doubles as an internal search transport. Rename/unlink correctness depends on careful `d_fsdata`, callback, and local dir-cache edit ordering.

## `sources/bpf-next/fs/afs/dir_edit.c`
- **Purpose:** Performs local in-memory edits of cached directory blobs after successful server-side operations, avoiding full directory re-downloads for add/remove/update cases.
- **Key symbols:** Bitmap helpers `afs_find_contig_bits()`, `afs_set_contig_bits()`, `afs_clear_contig_bits()`, block accessor `afs_dir_get_block()`, and mutators `afs_edit_dir_add()`, `afs_edit_dir_remove()`, `afs_edit_dir_update()`, `afs_mkdir_init_dir()`.
- **Dependencies/integration:** Depends on the on-disk/XDR directory layout from `xdr_fs.h`, the iterator/search helpers from `dir_search.c`, inode size helpers and dirtying via netfs/fscache, and is invoked from `dir.c`/`dir_silly.c` `edit_dir` operation hooks.
- **Risks/study notes:** This code must keep three structures consistent at once: slot bitmap, allocation counters, and directory hash chains. Any size mismatch, callback invalidation, missing dirent, or hash inconsistency forces `afs_invalidate_dir()`. Study it together with `afs_dir_search_bucket()` because add/remove must preserve exactly what hashed lookup expects.

## `sources/bpf-next/fs/afs/dir_search.c`
- **Purpose:** Implements hashed name lookup inside cached AFS directory content.
- **Key symbols:** `afs_dir_hash_name()`, `afs_dir_init_iter()`, `afs_dir_find_block()`, `afs_dir_search_bucket()`, `afs_dir_search()`. `iter->loop_check` is the corruption guard for hash-chain traversal.
- **Dependencies/integration:** Reads the same directory blob edited by `dir_edit.c` and loaded/validated by `dir.c`. Uses `validate_lock` ownership conventions from `afs_read_dir()` and returns directory version info used by lookup/revalidation logic.
- **Risks/study notes:** Hash-chain corruption, bad block lookup, or unexpected loops degrade to `-ESTALE` and directory invalidation. This file is small but central: it is the fast path that makes `afs_do_lookup()` prefer hash-table search before optional linear lookup-ahead/bulk-status fetches.

## `sources/bpf-next/fs/afs/dir_silly.c`
- **Purpose:** Handles AFS “silly rename” for unlinking files that are still open, mirroring NFS-style delayed deletion.
- **Key symbols:** `afs_sillyrename()`, `afs_do_silly_rename()`, `afs_silly_iput()`, `afs_do_silly_unlink()`, and the two operation tables `afs_silly_rename_operation` / `afs_silly_unlink_operation`.
- **Dependencies/integration:** Uses normal rename/remove RPCs through `fs_operation.c` and `fsclient.c`, edits cached directories through `dir_edit.c`, and relies on dentry lifecycle hooks from `dir.c` (`afs_d_iput()`).
- **Risks/study notes:** Correctness depends on dentry alias races, preserving `DCACHE_NFSFS_RENAMED`, and retaining `dvnode->silly_key` until final cleanup. `-ERESTARTSYS` during rename is treated conservatively by dropping dentries because the server-side outcome may be unknown.

## `sources/bpf-next/fs/afs/dynroot.c`
- **Purpose:** Implements the synthetic “dynamic root” namespace that exposes cells as automountable pseudo-directories plus `@cell` / `.@cell` symlinks.
- **Key symbols:** `afs_dynroot_lookup()`, `afs_dynroot_readdir()`, `afs_iget_pseudo_dir()`, `afs_lookup_atcell()`, `afs_dynroot_iget_root()`, and `afs_dynroot_dentry_operations`.
- **Dependencies/integration:** Builds pseudo inodes on top of the ordinary AFS vnode wrapper, uses cell discovery/reference APIs (`afs_lookup_cell()`, `afs_get_cell()` / `afs_unuse_cell()`), and reuses `afs_d_automount` for mount transitions.
- **Risks/study notes:** `dentry->d_fsdata` stores a cell reference for pseudo mountpoints, so release semantics matter. `@cell` link reads have distinct RCU and locked paths over `net->ws_cell`. This code is synthetic and bypasses normal directory blob machinery entirely.

## `sources/bpf-next/fs/afs/file.c`
- **Purpose:** Regular-file I/O layer integrating AFS with the Linux `netfs` helpers, page cache, mmap, splice, and writeback-key tracking.
- **Key symbols:** `afs_file_operations`, `afs_file_aops`, `afs_req_ops`, `afs_open()`, `afs_release()`, `afs_issue_read()`, `afs_fetch_data_operation`, `afs_add_open_mmap()` / `afs_drop_open_mmap()`.
- **Dependencies/integration:** Uses auth keys from open files, async RPC/data fetch from `fsclient.c`, operation lifecycle from `fs_operation.c`, callback validity from inode/vnode state, and fscache for cookie use/unuse.
- **Risks/study notes:** There are three related lifetimes to track: file auth key, cached writeback key, and per-request `netfs_priv`. Async fetch paths split completion across workqueue callbacks and server rotation. Mmap accounting feeds callback-break behavior through `cb_nr_mmap` and `open_mmaps`.

## `sources/bpf-next/fs/afs/flock.c`
- **Purpose:** Implements AFS-backed POSIX/BSD file locking, including client-side wait queues and periodic server lock extension.
- **Key symbols:** `afs_lock()`, `afs_flock()`, `afs_do_setlk()`, `afs_do_getlk()`, `afs_lock_work()`, `afs_next_locker()`, vnode `lock_state`, and `afs_lock_manager`.
- **Dependencies/integration:** Uses vnode status/permissions validation, RPC lock operations from `fsclient.c`, and per-vnode lists of pending/granted locks. VFS `file_lock` objects are mirrored into AFS-private queues through `afs_fl_copy_lock()` / `afs_fl_release_private()`.
- **Risks/study notes:** The state machine is subtle: local VFS lock granting is layered on top of a single server lock, so shared locks can bypass queue order and starve peers. Signal interruption, callback-based retry, and deferred unlock workqueue behavior are all correctness-sensitive.

## `sources/bpf-next/fs/afs/fs_operation.c`
- **Purpose:** Shared execution framework for fileserver-directed operations, covering allocation, vnode I/O serialization, RPC issue/wait, callback/error handling, and cleanup.
- **Key symbols:** `afs_alloc_operation()`, `afs_begin_vnode_operation()`, `afs_wait_for_operation()`, `afs_put_operation()`, `afs_do_sync_operation()`, plus the custom vnode I/O lock helpers.
- **Dependencies/integration:** Every higher-level path in `dir.c`, `file.c`, `inode.c`, `flock.c`, and `dir_silly.c` routes through this object. It also feeds server selection/probe state and invokes per-op hooks like `success`, `aborted`, `failed`, `edit_dir`, and `put`.
- **Risks/study notes:** This file is where local serialization and remote retry semantics meet. The ad hoc I/O lock is intentionally not a mutex because unlock may happen on a different thread. Study `dv_before`, `cb_break_before`, and `modification` setup here before reading status-commit logic in `inode.c`.

## `sources/bpf-next/fs/afs/fs_probe.c`
- **Purpose:** Probes fileserver endpoints, records responsiveness/capabilities, and schedules periodic reprobes for reachability and route preference.
- **Key symbols:** `afs_endpoint_state`, `afs_fs_probe_fileserver()`, `afs_fileserver_probe_result()`, `afs_wait_for_fs_probes()`, `afs_fs_probe_timer()`, `afs_fs_probe_dispatcher()`.
- **Dependencies/integration:** Works with async `FS.GetCapabilities` calls from `fsclient.c`, server/address lists, and operation-time server selection logic. Probe completion updates per-server flags like `AFS_SERVER_FL_RESPONDING`, `AFS_SERVER_FL_IS_YFS`, and preferred address indices.
- **Risks/study notes:** The probe state is RCU-replaced while callers may still wait on or inspect older versions, so refcount/RCU discipline is central. Fast vs slow polling queues are driven by last response quality; incorrect outstanding-server accounting would break cleanup or timer/work scheduling.

## `sources/bpf-next/fs/afs/fsclient.c`
- **Purpose:** XDR encode/decode layer and RPC call constructors for core AFS fileserver operations.
- **Key symbols:** Decoders `xdr_decode_AFSFid()`, `xdr_decode_AFSFetchStatus()`, `xdr_decode_AFSCallBack()`, `xdr_decode_AFSVolSync()`, plus many RPC builders such as `afs_fs_fetch_status()`, `afs_fs_fetch_data()`, `afs_fs_create_file()`, `afs_fs_rename()`, `afs_fs_store_data()`, `afs_fs_set_lock()`, `afs_fs_inline_bulk_status()`, `afs_fs_fetch_acl()`.
- **Dependencies/integration:** Consumed by the operation framework in `fs_operation.c`; decoded status/callback records are committed in `inode.c`; probe RPCs tie into `fs_probe.c`; lock completions feed `flock.c`.
- **Risks/study notes:** Padding, field widths, and operation variants matter: 32-bit vs 64-bit fetch/store/setattr paths are selected from server capability flags, and several server quirks are handled explicitly. The deliver-state machines are worth studying because they define how partial replies stream into page-cache or metadata consumers.

## `sources/bpf-next/fs/afs/inode.c`
- **Purpose:** Creates and updates Linux inodes from AFS vnode/status data, manages symlink payload caching, getattr/setattr, root inode construction, and inode eviction.
- **Key symbols:** `afs_inode_init_from_status()`, `afs_apply_status()`, `afs_vnode_commit_status()`, `afs_iget()`, `afs_root_iget()`, `afs_get_link()`, `afs_setattr()`, `afs_evict_inode()`.
- **Dependencies/integration:** Consumes status/callback results produced by `fsclient.c` and `fs_operation.c`, installs the file/dir/symlink ops from `file.c` and `dir.c`, and relies on netfs/fscache for cached content and writeback state.
- **Risks/study notes:** Data-version reconciliation is the critical invariant: expected increments allow local cache edits, unexpected jumps invalidate cached dir/data and may resize the file. Directory `stat.size` is intentionally reported from `remote_i_size`, not the locally edited blob size. Symlink content reuses the same single-buffer path as directories, so the `AFS_VNODE_DIR_READ` flag covers both cases.
