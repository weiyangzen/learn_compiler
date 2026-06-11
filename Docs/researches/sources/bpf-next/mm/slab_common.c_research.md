# Research: sources/bpf-next/mm/slab_common.c

Source group: `group-004017-32ffb4d42705`
Grouped report: `Docs/researches/groups/group-004017-32ffb4d42705_research.md`

## `sources/bpf-next/mm/slab_common.c`

Purpose: common slab allocator logic shared across allocator strategies. This file owns cache creation/merging policy, boot-time `kmalloc` cache setup, destruction/shrink paths, `/proc/slabinfo` reporting under `CONFIG_SLUB_DEBUG`, sensitive free helpers, BPF-visible cache lookup, tracepoint exports, and both simple and batched `kvfree_rcu()` implementations.

Important symbols and configuration:
- Global allocator state: `enum slab_state slab_state`, `LIST_HEAD(slab_caches)`, `DEFINE_MUTEX(slab_mutex)`, and root cache pointer `kmem_cache`.
- Merge policy: `SLAB_NEVER_MERGE`, `SLAB_MERGE_SAME`, boot params `slub_nomerge`/`slub_merge` and `slab_nomerge`/`slab_merge`, `slab_nomerge`, `slab_unmergeable()`, `slab_args_unmergeable()`, `find_mergeable()`, `__kmem_cache_alias()`.
- Cache creation/destruction: `calculate_alignment()`, `create_cache()`, exported `__kmem_cache_create_args()`, `kmem_cache_destroy()`, `kmem_cache_shrink()`, `create_boot_cache()`, `create_kmalloc_cache()`.
- Bucketed dynamic allocation API: exported `kmem_buckets_create()` guarded by `CONFIG_SLAB_BUCKETS`.
- `kmalloc` catalog/setup: `kmalloc_caches`, `kmalloc_size_index`, `kmalloc_info[]`, `setup_kmalloc_cache_index_table()`, `new_kmalloc_cache()`, `create_kmalloc_caches()`, `kmalloc_size_roundup()`, `kmalloc_fix_flags()`. Optional randomization support via `CONFIG_RANDOM_KMALLOC_CACHES`.
- Debug/observability: `kmem_dump_obj()` under `CONFIG_PRINTK`, `/proc/slabinfo` seq ops under `CONFIG_SLUB_DEBUG`, `dump_unreclaimable_slab()`, tracepoint exports for `kmalloc`, `kmem_cache_alloc`, `kfree`, `kmem_cache_free`.
- Security/sanitization: `kfree_sensitive()`, hardened usercopy validation in `__kmem_cache_create_args()`, freelist randomization under `CONFIG_SLAB_FREELIST_RANDOM`.
- BPF integration: `bpf_get_kmem_cache()` exposed as a BPF kfunc under `CONFIG_BPF_SYSCALL`.
- RCU deferred free: exported `kvfree_call_rcu()`, `kvfree_rcu_barrier()`, `kvfree_rcu_barrier_on_cache()`. Two variants exist: trivial synchronous fallback without `CONFIG_KVFREE_RCU_BATCHED`, and a large per-CPU batched implementation with workqueues, grace-period snapshots, shrinker support, and bulk free channels.

Dependencies and coupling visible here:
- Heavy reliance on internal slab hooks declared elsewhere: `do_kmem_cache_create()`, `__kmem_cache_shutdown()`, `__kmem_cache_release()`, `__kmem_cache_shrink()`, `get_slabinfo()`, `kmalloc_slab()`, `__kmalloc_index()`, `sysfs_slab_*()`, `debugfs_slab_release()`, `kasan_*()`, `kfence_*()`, `kmemleak_*()`, `__kfree_rcu_sheaf()`.
- Cross-subsystem integration with RCU, KASAN/KFENCE, memcg, DMA/SWIOTLB alignment rules, procfs/debugfs/sysfs, stack depot, tracepoints, BPF/BTF, and shrinker/workqueue infrastructure.
- Many behaviors are compile-time gated, so effective semantics differ substantially by kernel configuration.

Integration role:
- Acts as the policy/coordination layer above allocator-specific slab backends.
- Centralizes lifecycle rules so callers use stable exported APIs (`__kmem_cache_create_args`, `kmem_cache_destroy`, `kmalloc_size_roundup`, `kfree_sensitive`, `kvfree_call_rcu`) while backend details remain hidden.
- Bridges allocator internals to user/kernel observability (`/proc/slabinfo`, debug dumps, tracepoints) and to external consumers such as BPF.

Risks and sharp edges:
- Cache merging mutates `s->object_size` and `s->inuse` in aliases; this improves `kzalloc` clearing semantics but means merged-cache metadata depends on strict flag/alignment exclusion rules.
- `__kmem_cache_create_args()` modifies caller-supplied `args` fields (`usersize`, `useroffset`, `align`), so callers must treat the struct as mutable.
- Destruction is concurrency-sensitive: `kmem_cache_destroy()` must serialize against in-flight `kvfree_rcu()`, SLAB_TYPESAFE_BY_RCU`, deferred frees, KASAN quarantine, and sysfs/debugfs teardown.
- `kfree_sensitive()` zeroes the full allocated object size from `ksize()`, not just requested bytes; correct for secrecy, potentially expensive.
- Batched `kvfree_rcu()` path is complex: per-CPU state, three free channels, workqueue timing, fallbacks when page-cache nodes are unavailable, and partial cache-specific barriers. The comment in `kvfree_rcu_barrier_on_cache()` explicitly notes a TODO for true per-cache filtering.
- `kmalloc_fix_flags()` only warns and masks bad GFP bits, so misuse is tolerated at runtime rather than prevented.

Study notes:
- Read this file in three passes: cache lifecycle/merge policy, `kmalloc` cache table/bootstrap, then `kvfree_rcu()` batching.
- Pay attention to config forks: `CONFIG_SLUB_DEBUG`, `CONFIG_HARDENED_USERCOPY`, `CONFIG_SLAB_BUCKETS`, `CONFIG_RANDOM_KMALLOC_CACHES`, `CONFIG_SLAB_FREELIST_RANDOM`, `CONFIG_KVFREE_RCU_BATCHED`.
- The batched RCU free code uses “bulk page of pointers” (`struct kvfree_rcu_bulk_data`) as a one-page container; `KVFREE_BULK_MAX_ENTR` is derived from page size and structure layout.
- The `kmalloc_info[]` and `kmalloc_size_index[]` tables are ABI-relevant for size-class selection and boot-time slab naming/debug behavior.
