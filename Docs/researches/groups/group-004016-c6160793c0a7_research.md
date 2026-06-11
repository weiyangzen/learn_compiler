## `sources/bpf-next/mm/shmem.c`
- Purpose: main tmpfs/shmem implementation, covering inode/superblock lifecycle, page-cache and swap interaction, file/VMA operations, mount parsing, xattrs/ACLs/quota hooks, hugepage policy, and the minimal `!CONFIG_SHMEM` fallback.
- Important symbols: `struct shmem_falloc`, `struct shmem_options`, `shmem_inode_acct_blocks()/shmem_recalc_inode()`, `shmem_add_to_page_cache()/shmem_delete_from_page_cache()`, `shmem_swapin_folio()`, `shmem_get_folio_gfp()`, `shmem_writeout()`, `shmem_undo_range()`, `shmem_setattr()`, `shmem_fill_super()`, `shmem_parse_one()`, `shmem_init()`.
- Configuration surface: heavily split by `CONFIG_SHMEM`, `CONFIG_TMPFS`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_TMPFS_QUOTA`, `CONFIG_TMPFS_XATTR`, `CONFIG_UNICODE`, `CONFIG_NUMA`, and `CONFIG_USERFAULTFD`. Boot/sysfs knobs include `transparent_hugepage_shmem=`, `transparent_hugepage_tmpfs=`, `thp_shmem=`, and `/sys/.../shmem_enabled`.
- Dependencies and integration: ties VFS (`super_operations`, inode/file ops), MM/xarray/folios, swap layer, memcg accounting, NUMA mempolicy, quota, LSM xattr setup, userfaultfd, and THP policy together. Exports shared helpers such as `shmem_get_folio()`, `shmem_writeout()`, `shmem_file_setup*()`, `shmem_zero_setup*()`, and `shmem_read_folio_gfp()`.
- Risks: this file is concurrency-heavy and stateful. Correctness depends on lock ordering across `i_rwsem`, `inode->i_lock`, xarray locks, RCU lookups, and swapcache/pagecache transitions. Accounting is intentionally incremental and easy to regress, especially around truncation, swapin/writeout fallback, fallocate rollback, and large-folio splitting.
- Study notes: the main execution paths are `shmem_fault() -> shmem_get_folio_gfp()`, `shmem_writeout()`, `shmem_swapin_folio()`, and `shmem_fallocate()/shmem_undo_range()`. For mount behavior, read `shmem_fs_parameters`, `shmem_parse_one()`, `shmem_reconfigure()`, and `shmem_fill_super()` together.

## `sources/bpf-next/mm/shmem_quota.c`
- Purpose: implements an in-memory quota format (`QFMT_SHMEM`) for tmpfs, preserving quota limits without backing files.
- Important symbols: `struct quota_id` stores per-ID limits in an rb-tree; `shmem_read_file_info()` allocates the tree and grace/default limits; `shmem_acquire_dquot()` materializes or creates entries; `shmem_release_dquot()` persists limits back or deletes empty/fake entries; `shmem_quota_format` and `shmem_quota_operations` are the integration points.
- Dependencies and integration: relies on generic quota infrastructure (`dquot`, `quota_info`, `mem_dqinfo`) but replaces persistent-file behavior with `dqi_priv` pointing to an rb-tree. It is enabled by `shmem.c` via `shmem_enable_quotas()` and registered from `shmem_init()`.
- Risks: quota state durability exists only in memory, so shrink/drop behavior must not lose live limit data. The code serializes tree access with `dqio_sem` plus per-dquot locking; mistakes here would corrupt limit persistence or race with `dqget()/dqput()`. `shmem_is_empty_dquot()` also bakes in tmpfs-wide default hard limits from `sbinfo->qlimits`.
- Study notes: read this beside the quota paths in `shmem_inode_acct_blocks()` and superblock setup. The rb-tree is keyed by raw `qid_t` converted through `init_user_ns`, so namespace assumptions matter.

## `sources/bpf-next/mm/show_mem.c`
- Purpose: generic MM diagnostics for memory summaries, including `si_mem_available()`, `si_meminfo()`, per-node variants, and the detailed `__show_mem()` dump.
- Important symbols: `_totalram_pages`, `totalreserve_pages`, `totalcma_pages`, `si_mem_available()`, `show_free_areas()`, and `__show_mem()`.
- Dependencies and integration: consumes vmstat/node/zone state, cpuset filtering, hugetlb reporting, swap-cache reporting, and optional allocation profiling. Output is built from global and per-node page-state counters rather than walking objects directly.
- Risks: `si_mem_available()` is an estimate, not a hard guarantee; it intentionally discounts only part of page cache and reclaimable slab. Diagnostic output is mostly lockless snapshotting, so values can be transient or internally inconsistent under heavy churn.
- Study notes: `show_mem_node_skip()` explains cpuset-aware filtering. `show_free_areas()` is the core printer: first global totals, then per-node totals, then per-zone watermarks/free lists, then hugetlb and swap-cache summaries.

## `sources/bpf-next/mm/shrinker.c`
- Purpose: core shrinker registry and reclaim dispatch, including global and memcg-aware shrinkers, deferred scan accounting, and lifecycle management for dynamically allocated shrinkers.
- Important symbols: global `shrinker_list`/`shrinker_mutex`; memcg-only `shrinker_info`, `shrinker_idr`, `set_shrinker_bit()`, `expand_shrinker_info()`; reclaim engine `do_shrink_slab()` and public `shrink_slab()`; lifecycle APIs `shrinker_alloc()`, `shrinker_register()`, `shrinker_free()`.
- Dependencies and integration: sits between reclaim code and individual shrinkers. Uses RCU, refcounting, tracepoints (`trace_mm_shrink_slab_*`), memcg/node metadata, and debugfs helpers from `shrinker_debug.c`.
- Risks: correctness depends on careful RCU/refcount sequencing so shrinkers are neither missed nor freed while in use. Memcg mode adds another layer: per-node bitmaps, deferred counters, dynamic array expansion, and reparenting on cgroup teardown.
- Study notes: `do_shrink_slab()` is the policy core for deciding scan depth from `count_objects()`, priority, `seeks`, and deferred work. Compare the two dispatch paths: `shrink_slab_memcg()` bitmap walk versus global `list_for_each_entry_rcu()` traversal.

## `sources/bpf-next/mm/shrinker_debug.c`
- Purpose: debugfs frontend for shrinkers, exposing object counts and a manual scan trigger.
- Important symbols: `shrinker_debugfs_count_show()`, `shrinker_debugfs_scan_write()`, `shrinker_debugfs_add()`, `shrinker_debugfs_rename()`, `shrinker_debugfs_detach()/remove()`, and late init `shrinker_debugfs_init()`.
- Dependencies and integration: uses `shrinker_mutex` and `shrinker_list` from the shrinker core, plus memcg iteration and debugfs helpers. Each registered shrinker gets `count` and `scan` files under `/sys/kernel/debug/shrinker/...`.
- Risks: manual `scan` writes invoke arbitrary shrinker `scan_objects()` callbacks with caller-supplied memcg ID, node, and scan count; the file validates input but otherwise trusts shrinker implementations. Count enumeration can be interrupted by signals during memcg iteration.
- Study notes: `count` aggregates `count_objects()` per node and memcg; `scan` is imperative and non-seekable. Naming is managed separately so shrinkers can be renamed without re-registering.

## `sources/bpf-next/mm/shuffle.c`
- Purpose: optional page allocator hardening that randomizes eligible free-list ordering and provides a low-cost random tail/head choice helper.
- Important symbols: static key `page_alloc_shuffle_key`, boot/module param handler `shuffle_param_set`, `__shuffle_zone()`, `__shuffle_free_memory()`, `shuffle_valid_page()`, and `shuffle_pick_tail()`.
- Dependencies and integration: works on buddy free lists under zone lock, depends on `shuffle.h` wrappers and a static branch so the feature can be compiled in but inactive. `shuffle_pick_tail()` is a lightweight bit-consumer used by allocation/free-list placement logic elsewhere.
- Risks: the shuffle is explicitly best-effort, not unbiased cryptographic randomization. It only swaps free buddy pages of the same order and migratetype, and runs under zone locking with periodic unlock/resched windows; behavior is safe but approximate.
- Study notes: `__shuffle_zone()` performs a Fisher-Yates-like sweep over PFNs aligned to `SHUFFLE_ORDER`, retrying a bounded number of times to find a valid swap peer.

## `sources/bpf-next/mm/shuffle.h`
- Purpose: public interface for page allocator shuffling, with static-key gating and no-op fallbacks when `CONFIG_SHUFFLE_PAGE_ALLOCATOR` is off.
- Important symbols: `SHUFFLE_ORDER`, `DECLARE_STATIC_KEY_FALSE(page_alloc_shuffle_key)`, wrappers `shuffle_free_memory()`, `shuffle_zone()`, `is_shuffle_order()`, and fallback `shuffle_pick_tail()`.
- Dependencies and integration: included by allocator code that wants shuffle-aware behavior without paying runtime cost when disabled. The wrappers centralize the static-branch check.
- Risks: behavior changes are entirely compile/config/runtime-key dependent; callers must not assume shuffling exists just because the header is present.
- Study notes: `SHUFFLE_ORDER` is `MAX_PAGE_ORDER`, so this feature targets high-order free-list organization rather than arbitrary page movement.

## `sources/bpf-next/mm/slab.h`
- Purpose: internal slab allocator header defining the core `struct slab`, `struct kmem_cache`, helper APIs, feature flags, and cross-subsystem hooks for SLUB/slab internals.
- Important symbols: `struct freelist_counters`, `struct slab`, `struct kmem_cache`, `page_slab()/slab_folio()/slab_page()`, `kmalloc_slab()`, `cache_has_sheaves()`, `slab_obj_exts()` family, `cache_vmstat_idx()`, `slab_want_init_on_alloc()/free()`, and debug/sysfs helpers.
- Configuration surface: many layout and helper paths are conditional on `CONFIG_64BIT`, freelist ABA support, `CONFIG_MEMCG`, `CONFIG_SLAB_OBJ_EXT`, `CONFIG_SYSFS`, `CONFIG_SLUB_DEBUG`, `CONFIG_KASAN_GENERIC`, `CONFIG_HARDENED_USERCOPY`, `CONFIG_SLAB_FREELIST_RANDOM`, and others.
- Dependencies and integration: this is a structural bridge between `struct page`/folios, kmalloc caches, memcg hooks, KASAN/KMSAN/KFENCE, sysfs/debugfs, RCU freeing, and slab debugging. The `SLAB_MATCH` assertions enforce field overlay with `struct page`.
- Risks: layout assumptions are critical. The `struct slab` overlay, atomic freelist/counter packing, optional ABA-safe cmpxchg, and tagged metadata access are all easy places for subtle ABI or memory-ordering bugs. Many helpers only make sense under specific config combinations.
- Study notes: start with `struct slab` and the compile-time assertions, then `struct kmem_cache`, then `kmalloc_slab()` and the object-index helpers. The `slab_obj_exts()` path is the clearest example of how slab metadata is multiplexed with memcg/KASAN concerns.
