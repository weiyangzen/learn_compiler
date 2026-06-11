## `sources/bpf-next/fs/ocfs2/stack_user.c`
- Purpose: implements the `"user"` OCFS2 cluster stack plugin, bridging OCFS2 to `fs/dlm` plus a userspace control daemon via `/dev/ocfs2_control`.
- Control protocol: handshake states (`INVALID/READ/PROTOCOL/VALID`), fixed protocol tag `T01\n`, then text commands `SETN`, `SETV`, and `DOWN`. `ocfs2_control_install_private()` commits per-file handshake state into global node/protocol state only when both node and version are present.
- Important symbols: `struct ocfs2_live_connection` tracks per-mount lockspace/runtime state; `struct ocfs2_control_private` stores per-open handshake progress; `running_proto`, `ocfs2_control_this_node`, and `ocfs2_control_opened` are global coordination points.
- DLM integration: `user_dlm_lock/unlock`, `user_plock`, AST wrappers, and version negotiation via a dedicated `VERSION_LOCK` LVB. `get_protocol_version()` uses EX->PR conversion or PR readback to converge all nodes on a compatible protocol.
- Recovery/integration role: `ocfs2_ls_ops` wires DLM recovery callbacks into OCFS2 recovery handling, and `user_cluster_connect()` decides between `WITH_CONTROLD` and `NO_CONTROLD` modes based on `dlm_new_lockspace()` results.
- Risks: global singleton control state means all mounts share one negotiated node/protocol; valid daemon close with active connections triggers `emergency_restart()`; several waits (`wait_for_completion`, `wait_event`) have no timeout; protocol parsing is strict fixed-length text and rejects any framing deviation.

## `sources/bpf-next/fs/ocfs2/stackglue.c`
- Purpose: central stack abstraction layer that lets OCFS2 mount logic use either the classic `"o2cb"` stack or the `"user"` stack through a single plugin interface.
- Important globals/config: `locking_max_version`, `cluster_stack_name`, `active_stack`, plugin registry `ocfs2_stack_list`, sysctl `fs/ocfs2/nm/hb_ctl_path`, and sysfs attributes under `/sys/fs/ocfs2/`.
- Core flow: `ocfs2_cluster_connect()` allocates `ocfs2_cluster_connection`, validates requested locking protocol against `locking_max_version`, resolves/pins the stack driver via `ocfs2_stack_driver_get()`, then delegates to plugin `->connect()`. All DLM/plock exports are thin wrappers over `active_stack->sp_ops`.
- Plugin lifecycle: `ocfs2_stack_glue_register/unregister()` publish stack plugins and copy the current max protocol into each plugin’s `sp_max_proto`; `request_module("ocfs2_stack_%s", ...)` provides lazy loading.
- Userspace integration: `ocfs2_cluster_hangup()` invokes `ocfs2_hb_ctl -K -u <group>` via `call_usermodehelper()` after unmount to satisfy tooling expectations.
- Risks: stack selection is process-global, not per-mount; many exported helpers assume `active_stack` is valid; `ocfs2_loaded_cluster_plugins_show()` writes with `snprintf(buf, remain, ...)` instead of advancing `buf`, so multi-plugin output looks suspect; label-length matching is rigid and enforced at runtime.

## `sources/bpf-next/fs/ocfs2/stackglue.h`
- Purpose: shared OCFS2 cluster-stack API and ABI surface between filesystem code and stack plugins.
- Key types: `ocfs2_protocol_version`, `ocfs2_dlm_lksb`, `ocfs2_locking_protocol`, `ocfs2_cluster_connection`, `ocfs2_stack_operations`, and `ocfs2_stack_plugin`.
- Important constants: synthetic `DLM_LKF_LOCAL`, local shadows of `GROUP_NAME_MAX` and `CLUSTER_NAME_MAX`, and the `ocfs2_dlm_lksb` union that reserves enough space for either legacy or fs/dlm lock-status layouts plus LVB storage.
- Integration role: declares the exported cluster lifecycle (`ocfs2_cluster_connect/disconnect/...`), DLM wrappers, plock helpers, protocol-version setter, and plugin register/unregister hooks.
- Risks: several constants explicitly shadow external/internal definitions, so header drift would be dangerous; the `ocfs2_dlm_lksb` layout is relied on by low-level stack code and on-heap inode embedding, so structural changes are ABI-sensitive.
- Study note: this header is the map for how OCFS2 proper stays stack-agnostic while stack drivers handle transport- and DLM-specific details.

## `sources/bpf-next/fs/ocfs2/suballoc.c`
- Purpose: implements OCFS2 suballocation for metadata blocks, inodes, and cluster bitmap space, including reservation, allocation, freeing, validation, stealing from peer slots, and reclaiming empty groups.
- Main flow: reserve via `ocfs2_reserve_*()` -> search/claim via `ocfs2_claim_suballoc_bits()` and `ocfs2_search_chain()/ocfs2_search_one_group()` -> update dinode/group descriptor counts with journaling -> return block/cluster locations. Freeing runs through `_ocfs2_free_suballoc_bits()` and may reclaim whole suballoc groups back to the main bitmap.
- Important symbols: `struct ocfs2_suballoc_result`, `struct ocfs2_alloc_context`, group-descriptor validators, contiguous/discontiguous block-group allocators, steal-slot helpers, and the two-phase inode placement helpers `ocfs2_find_new_inode_loc()` / `ocfs2_claim_new_inode_at_loc()`.
- Dependencies: heavy coupling to journaling, inode locking, system-file lookup, local alloc, truncate log reclaim, metadata ECC/block validation, and metadata cache invalidation (`ocfs2_remove_from_cache`).
- Feature-sensitive logic: discontiguous block groups are gated by `ocfs2_supports_discontig_bg()`, cluster-bitmap allocations track `bg_contig_free_bits`, and some resize-time validation paths intentionally log without forcing readonly.
- Risks: error handling is intricate and spans multiple metadata objects; hint group descriptors may be stale/released and are specially retried; reclaiming a suballoc group into the global bitmap mutates two allocators in one path; several optimizations depend on accurate cached hints (`ac_last_group`, steal slots, chain relinking) and are easy places for subtle corruption bugs if invariants break.
- Study note: the most useful reading path is `ocfs2_reserve_suballoc_bits()` -> `ocfs2_claim_suballoc_bits()` -> `ocfs2_search_chain()` -> `ocfs2_block_group_set_bits()`, then the inverse free path.

## `sources/bpf-next/fs/ocfs2/suballoc.h`
- Purpose: public interface and state carrier for the suballocator code.
- Important symbols: `group_search_t`, `struct ocfs2_alloc_context`, allocation modes (`OCFS2_AC_USE_LOCAL`, `...MAIN`, `...INODE`, `...META`, `...MAIN_DISCONTIG`), and helpers such as `ocfs2_alloc_context_bits_left()`, `ocfs2_which_suballoc_group()`, and `ocfs2_is_cluster_bitmap()`.
- API surface: reservation helpers (`ocfs2_reserve_new_metadata`, `ocfs2_reserve_new_inode`, `ocfs2_reserve_clusters`), claim helpers, free/release helpers, descriptor readers/validators, allocator locking, inode-bit testing, and two-phase inode-location routines.
- Integration role: this is the contract used by inode, extent, localalloc, and truncate/recovery code when they need reserved allocator state carried across transactions.
- Risks: `ac_find_loc_only` / `ac_find_loc_priv` are explicitly hacky ordering support for delayed inode placement; callers must pair reservation and cleanup carefully because `ac_inode`, locks, and buffer refs live inside the context.

## `sources/bpf-next/fs/ocfs2/super.c`
- Purpose: OCFS2 filesystem module entry point and mount lifecycle implementation: fs-context parsing, superblock probing/validation, `ocfs2_super` initialization, mount/remount/unmount, quotas, recovery, debugfs, and fatal error policy.
- Mount/configuration: `struct mount_options`, `ocfs2_param_spec`, and `ocfs2_parse_param()` define options such as heartbeat mode, `cluster_stack`, `localalloc`, `inode64`, quotas, coherency, reservation levels, and `journal_async_commit`. `ocfs2_check_set_options()` enforces feature compatibility.
- Core lifecycle: `ocfs2_fill_super()` probes the disk, initializes `ocfs2_super`, validates heartbeat/userspace stack constraints, mounts the volume via `ocfs2_mount_volume()`, creates sysfs/debugfs state, then enables quotas and orphan scanning. Teardown mirrors this in `ocfs2_dismount_volume()`.
- Important dependencies: cluster stack/DLM init, system inode lookup, journal init/load, local alloc recovery, replay-slot and orphan-scan infrastructure, debugfs, quota framework, and blockcheck/ECC validation.
- Error policy: `ocfs2_error()` / `ocfs2_abort()` ultimately route to `ocfs2_handle_error()`, which can return `-EIO`, remount readonly, or panic depending on mount options and severity.
- Risks: mount/unmount has many partial-failure cleanup branches; remount forbids changing several behaviors mid-flight; hard-readonly and userspace-stack validation are strict; `ocfs2_show_options()` appears to print `dir_resv_level` using `osb_resv_level` instead of `osb_dir_resv_level`; correctness depends on large cross-file state in `ocfs2_super`.
- Study note: read in this order: `ocfs2_init_fs_context()` -> `ocfs2_parse_param()` -> `ocfs2_fill_super()` -> `ocfs2_initialize_super()` -> `ocfs2_mount_volume()` -> `ocfs2_check_volume()`.

## `sources/bpf-next/fs/ocfs2/super.h`
- Purpose: minimal superblock-level public header for fatal/nonfatal filesystem error helpers and signal masking helpers.
- Important symbols: `ocfs2_error()` and `ocfs2_abort()` macros wrap `__PRETTY_FUNCTION__`, so log messages preserve the call site without each caller formatting it manually.
- Integration role: widely included by OCFS2 code that needs to fail the filesystem consistently or temporarily block signals around sensitive operations.
- Risks: these APIs are intentionally policy-bearing, not just logging; callers choosing `ocfs2_abort()` are escalating to panic-capable behavior via `super.c`.

## `sources/bpf-next/fs/ocfs2/symlink.c`
- Purpose: fast-symlink support for OCFS2, specifically reading inline symlink contents from the dinode into the page cache/folio cache.
- Main logic: `ocfs2_fast_symlink_read_folio()` reads the inode block, takes `fe->id2.i_symlink` as inline link data, bounds length with `ocfs2_fast_symlink_chars()`, and copies it into the folio including the trailing NUL.
- Exposed ops: `ocfs2_fast_symlink_aops` provides `.read_folio`; `ocfs2_symlink_inode_operations` uses generic `page_get_link` plus OCFS2 getattr/setattr/xattr/fiemap hooks.
- Dependencies: inode-block read path, fast-symlink size helper from other OCFS2 code, folio API, and regular inode attribute/xattr operations.
- Risks: correctness assumes on-disk fast symlink data is NUL-terminated within `ocfs2_fast_symlink_chars()`, because the code copies `len + 1`; corruption in inline symlink contents would surface here.

## `sources/bpf-next/fs/ocfs2/symlink.h`
- Purpose: tiny header exposing symlink inode/address-space operations and a helper to classify fast symlinks.
- Important symbol: `ocfs2_inode_is_fast_symlink()` treats `S_ISLNK(inode->i_mode) && inode->i_blocks == 0` as the fast-symlink predicate.
- Integration role: lets inode setup code decide whether symlink contents live inline or in regular data blocks.
- Risk: the heuristic depends on OCFS2’s inode accounting convention that inline symlinks consume zero data blocks.

## `sources/bpf-next/fs/ocfs2/sysfile.c`
- Purpose: lookup and cache OCFS2 system-file inodes, both global and per-slot local ones.
- Main flow: `ocfs2_get_system_file_inode()` first consults cached pointers in `osb->global_system_inodes` or lazily allocated `osb->local_system_inodes`; on cache miss it resolves the system-file name in `osb->sys_root_inode`, looks up the block number, and `iget`s the inode.
- Important symbols: `is_global_system_inode()`, `get_local_system_inode()`, `_ocfs2_get_system_file_inode()`, and the `system_file_mutex`-guarded cache population path.
- Dependencies: system-file naming, directory lookup, inode instantiation, and optional lockdep class assignment for system-inode cluster locks.
- Integration role: central service used all over mount, allocation, journal, quota, and recovery code whenever a reserved OCFS2 metadata inode is needed.
- Risks: lazy allocation failure for `local_system_inodes` degrades to uncached lookup instead of hard failure; cache lifetime is refcount-based and must be paired with `ocfs2_release_system_inodes()`; lockdep special-casing for some inode types means those locks intentionally lose normal dependency tracking.

## `sources/bpf-next/fs/ocfs2/sysfile.h`
- Purpose: exports the system-file inode lookup entry point.
- Important symbol: `ocfs2_get_system_file_inode(struct ocfs2_super *osb, int type, u32 slot)`.
- Integration role: keeps callers decoupled from the cache and lookup mechanics in `sysfile.c`.
- Study note: the `type`/`slot` contract is meaningful because some system inodes are global while others are per-node-slot locals.

## `sources/bpf-next/fs/ocfs2/uptodate.c`
- Purpose: cluster-aware metadata-buffer freshness tracking layered on top of local `buffer_head` flags, since `buffer_uptodate()` alone is insufficient in a clustered filesystem.
- Design: each `ocfs2_caching_info` owns either a small inline array cache or an RB-tree of cached block numbers. `ocfs2_buffer_uptodate()` trusts a buffer only if it is locally uptodate and either journal-owned locally or present in this metadata cache.
- Important symbols: `struct ocfs2_meta_cache_item`, cache init/purge helpers, `ocfs2_set_buffer_uptodate()`, `ocfs2_set_new_buffer_uptodate()`, `ocfs2_remove_from_cache()`, and tree expansion from inline-array mode.
- Dependencies: caller-supplied cache and I/O locks via `ocfs2_caching_operations`, buffer-head state, journal state (`buffer_jbd`), and tracepoints/logging.
- Integration role: used by I/O and metadata paths to avoid stale reads after remote node updates without pinning `buffer_head`s indefinitely.
- Risks: insertion failure on `ENOMEM` is tolerated and becomes a performance issue, not a correctness failure; correctness depends on callers purging/removing cached blocks whenever metadata ownership changes; tree expansion/removal logic is subtle and assumes `co_io_lock()` serializes inserters.
- Study note: read together with the header comments and with callers in metadata I/O paths; this file only tracks block identities, not data contents.

## `sources/bpf-next/fs/ocfs2/uptodate.h`
- Purpose: public API for the cluster metadata freshness cache.
- Important symbols: `struct ocfs2_caching_operations` defines the lock/owner/super callbacks every cache user must supply; exported helpers cover cache init/exit, I/O lock wrappers, freshness tests, insert/remove, and read-ahead detection.
- Integration role: abstracts cache policy from the owning object so inode-like metadata holders can reuse the same stale-buffer defense mechanism.
- Risks: the API contract explicitly pushes locking discipline onto callers; misuse of `co_cache_lock`/`co_io_lock` will undermine the correctness guarantees provided by `uptodate.c`.
