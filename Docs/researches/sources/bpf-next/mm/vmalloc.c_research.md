# Research: sources/bpf-next/mm/vmalloc.c

Source group: `group-004021-6e24547cb94a`
Grouped report: `Docs/researches/groups/group-004021-6e24547cb94a_research.md`

## `sources/bpf-next/mm/vmalloc.c`
Purpose: core kernel implementation of vmalloc/vmap/ioremap virtual address management. It builds and tears down kernel page-table mappings, owns the global kernel virtual address allocator, supports lazy unmap/TLB flushing, powers `vmalloc*`, `vmap`, `vm_map_ram`, sparse vm areas, `/proc/vmallocinfo`, and early-boot vm area registration.

Important symbols/configuration:
- Huge-mapping controls: `ioremap_max_page_shift` via `nohugeiomap`, `vmap_allow_huge` via `nohugevmalloc`, gated by `CONFIG_HAVE_ARCH_HUGE_VMAP` / `CONFIG_HAVE_ARCH_HUGE_VMALLOC`.
- Page-table walkers/builders: `vmap_pte_range`, `vmap_pmd_range`, `vmap_pud_range`, `vmap_p4d_range`, `vmap_range_noflush`, `vunmap_*`.
- Public mapping helpers: `vmap_page_range`, `ioremap_page_range`, `vmap_pages_range[_noflush]`, `vm_area_map_pages`, `vm_area_unmap_pages`, `vmalloc_to_page`, `vmalloc_to_pfn`.
- Global KVA allocator structures: `free_vmap_area_root`, `free_vmap_area_list`, `struct vmap_node`, `struct rb_list`, augmented RB tree callbacks via `subtree_max_size`.
- Allocation core: `alloc_vmap_area`, `__alloc_vmap_area`, `find_vmap_lowest_match`, `va_clip`, `merge_or_add_vmap_area_augment`, `free_vmap_area[_noflush]`.
- Small-allocation fast path: `struct vmap_block`, `struct vmap_block_queue`, `vb_alloc`, `vb_free`, `vm_map_ram`, `vm_unmap_ram`.
- High-level APIs: `__vmalloc_node_range_noprof`, `__vmalloc_area_node`, `vmalloc_noprof`, `vzalloc_noprof`, `vmalloc_user_noprof`, `vmalloc_32_noprof`, `vrealloc_node_align_noprof`.
- Lazy purge and reclaim: `vmap_lazy_nr`, `lazy_max_pages`, `__purge_vmap_area_lazy`, `reclaim_and_purge_vmap_areas`, notifier chain `vmap_notify_list`.
- Diagnostics/export: tracepoints from `trace/events/vmalloc.h`, `/proc/vmallocinfo`, `vmalloc_dump_obj`, exported symbols for major APIs.

Dependencies and interactions:
- Heavy coupling to architecture page-table helpers and TLB/cache operations: `pgd/p4d/pud/pmd/pte` APIs, `flush_cache_vmap`, `flush_tlb_kernel_range`, `arch_sync_kernel_mappings`, huge-PTE helpers.
- Integrates with sanitizers/debugging: KASAN, KMSAN, kmemleak, debug_pagealloc, page owner/debug objects.
- Uses kernel memory-management infrastructure: memcg-aware GFP scoping, shrinker API, workqueues, per-CPU data, RCU, xarray, notifier chains, NUMA allocation paths.
- Feeds user/kernel interfaces: vmalloc/vfree consumers, percpu allocator (`pcpu_get_vm_areas`), user mappings (`remap_vmalloc_range`), `/proc/vmallocinfo`.

Risks and sharp edges:
- Address-space bookkeeping is concurrency-heavy and split across busy/free/lazy trees, per-node pools, and per-CPU block queues; lock ordering and lazy purge behavior are correctness-critical.
- Many paths assume strict alignment/range invariants and use `BUG_ON`/`WARN_ON`; malformed callers or internal corruption can escalate to hard failures.
- Huge-vmap support changes mapping granularity and tail-page behavior; callers relying on page-by-page assumptions need care.
- Lazy unmap/purge deliberately delays TLB flushes; reusers of physical pages depend on `vm_unmap_aliases`/purge machinery being correct.
- `vrealloc_node_align_noprof` is intentionally incomplete for in-place grow/shrink heuristics; it mostly reallocates rather than resizing mappings.

Study notes:
- Read in layers: page-table map/unmap helpers -> global free-space allocator -> `vm_map_ram` block allocator -> high-level `__vmalloc_node_range_noprof`.
- The augmented RB tree is the allocator’s key optimization: `subtree_max_size` enables lowest-fit search without linear scans.
- `struct vmap_node` is the scalability pivot: busy/lazy trees partition by address-derived node ID, while free space remains global.
- Watch the distinction between reserving VA space (`get_vm_area*` / `alloc_vmap_area`) and backing it with pages (`__vmalloc_area_node` / `vmap_pages_range`).
