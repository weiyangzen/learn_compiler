## `sources/bpf-next/mm/sparse-vmemmap.c`
- Purpose: builds and tears down the virtual memmap (`struct page` backing) for sparse memory, including normal RAM, `dev_pagemap` ranges, hugetlb vmemmap optimization, and memory hotplug subsection handling.
- Important symbols: `vmemmap_alloc_block*()` choose slab/bootmem/altmap backing; `vmemmap_pgd/p4d/pud/pmd/pte_populate()` instantiate page-table levels; `vmemmap_populate_range()` maps base pages; `vmemmap_populate_hugepages()` tries PMD-sized mappings via weak arch hooks `vmemmap_set_pmd()` / `vmemmap_check_pmd()`.
- Device/optimization paths: `vmem_altmap_*()` allocates memmap storage from device-managed PFNs; `vmemmap_populate_compound_pages()` reuses tail-page metadata for compound `ZONE_DEVICE` layouts; `vmemmap_populate_hvo()` / `vmemmap_wrprotect_hvo()` support hugetlb vmemmap dedup + later write-protect of mirrored tails.
- Hotplug integration: `__populate_section_memmap()` is the section-level entrypoint; under `CONFIG_MEMORY_HOTPLUG`, `section_activate()` / `section_deactivate()` manipulate subsection bitmaps, memmap backing, and `mem_section_usage`; `sparse_add_section()` / `sparse_remove_section()` wrap the public add/remove flow.
- Dependencies: page-table helpers from `init_mm`, `memmap_alloc()`, `sparse_buffer_alloc()`, `mem_section` metadata, `dev_pagemap`, `hugetlb_vmemmap_*()`, and boot-time vs runtime allocators.
- Risks/study notes: many paths assume alignment to `PAGES_PER_SUBSECTION` or `PAGE_SIZE`; `VMEMMAP_POPULATE_PAGEREF` must stay balanced with freeing paths; compound-section reuse assumes sequential population; early-section freeing vs reused `usage` maps is subtle and worth tracing with `SECTION_HAS_MEM_MAP` / `SECTION_IS_ONLINE`.

## `sources/bpf-next/mm/sparse.c`
- Purpose: owns core sparsemem section metadata initialization, from early “memory present” discovery to per-node memmap allocation and section activation during boot.
- Important symbols: global `mem_section` storage (flat or `CONFIG_SPARSEMEM_EXTREME` indirect roots); `section_to_node_table` for `NODE_NOT_IN_PAGE_FLAGS`; `sparse_index_init()` allocates root arrays for section descriptors on demand.
- Boot flow: `memblocks_present()` walks memblock ranges and marks sections present through `memory_present()`; `sparse_init()` groups consecutive present sections by NUMA node, then calls `sparse_init_nid()` to allocate memmap backing and `mem_section_usage`.
- Allocation helpers: `section_map_size()` defines memmap backing size and alignment; `sparse_buffer_init()/alloc()/fini()` provide a preallocated aligned buffer for section memmaps; `sparse_usage_init()` batches `mem_section_usage` allocation.
- Integration role: this file is the orchestration layer above `__populate_section_memmap()`; with `CONFIG_SPARSEMEM_VMEMMAP` that implementation comes from `sparse-vmemmap.c`, otherwise a direct allocator here is used.
- Risks/study notes: boot-time state is temporarily encoded in `section_mem_map` via `sparse_encode_early_nid()` and later overwritten, so ordering matters; failure in `sparse_init_nid()` zeroes uninitialized sections to keep the model consistent; `__highest_present_section_nr` exists to bound later scans.

## `sources/bpf-next/mm/swap.c`
- Purpose: implements core folio/LRU batching and release paths, plus global swap VM tunables such as `page_cluster`.
- Important symbols: per-CPU `cpu_fbatches` holds deferred `folio_batch` queues for LRU add, activate, deactivate, lazyfree, and move-tail operations; `folio_batch_add_and_move()` is the common batching entry.
- Folio lifecycle: `__folio_put()` handles final release for normal, zone-device, and hugetlb folios; `folios_put_refs()` / `release_pages()` batch refcount drops, LRU removal, memcg uncharge, and final freeing.
- LRU transitions: `folio_add_lru()`, `folio_mark_accessed()`, `folio_activate()`, `folio_deactivate()`, `deactivate_file_folio()`, `folio_mark_lazyfree()`, and `folio_rotate_reclaimable()` implement the visible folio state machine; behavior changes under `CONFIG_LRU_GEN`.
- Drain/control paths: `lru_add_drain*()` flush per-CPU batches; SMP `lru_add_drain_all()` uses a global generation counter and workqueues to avoid repeated full-system drains; `lru_cache_disable()` synchronizes against readers with RCU before draining all CPUs.
- Risks/study notes: correctness depends on exact lock/preemption/IRQ discipline and on `folio_test_clear_lru()` ownership rules; `page_cluster` is set here but consumed by swap readahead in `swap_state.c`; memcg reparenting only moves list/accounting state, not individual folios.

## `sources/bpf-next/mm/swap.h`
- Purpose: internal swap MM header defining cluster geometry, swap-cluster metadata, inline lookup/locking helpers, and prototypes for swap cache and swap I/O paths.
- Important symbols/config: `SWAPFILE_CLUSTER` is `HPAGE_PMD_NR` with `CONFIG_THP_SWAP`, otherwise `256`; `swap_entry_order(order)` collapses to `0` without THP swap; `struct swap_cluster_info` carries cluster lock, usage count, flags, swap table pointer, optional overflow table, and list links.
- Lookup helpers: `__swap_type_to_info()`, `__swap_entry_to_info()`, `__swap_offset_to_cluster()`, and `swp_cluster_offset()` map types/entries/offsets to the owning `swap_info_struct` and cluster; helpers warn if device refs appear dead.
- Locking contract: `swap_cluster_lock()` / `swap_cluster_get_and_lock()` protect cluster metadata and swap-table entries; comments explicitly require callers to stabilize the swap device via refcount or higher-level locks.
- Swap-cache contract: declarations for `folio_alloc_swap()`, `folio_dup_swap()`, `folio_put_swap()`, `swap_cache_*()`, `read_swap_cache_async()`, `swapin_readahead()`, and `swapin_folio()` define the main cross-file interfaces used by `swap_state.c` and `swapfile.c`.
- Risks/study notes: many helpers are only safe when the entry/type is already known-valid; `folio_matches_swap_entry()` is critical for large-folio alignment races; the `#else !CONFIG_SWAP` stubs silently degrade behavior, so call sites must tolerate NULL / `-EINVAL` returns.

## `sources/bpf-next/mm/swap_cgroup.c`
- Purpose: stores per-swap-entry memcg IDs in a compact side map, allowing swap charge ownership to survive after folios leave memory.
- Data layout: `struct swap_cgroup` is one `atomic_t` packing `ID_PER_SC` `unsigned short` IDs; `ID_SHIFT`/`ID_MASK` derive bit positions, and compile-time assertions enforce the packing assumptions.
- Important symbols: `__swap_cgroup_id_lookup()` reads one packed ID; `__swap_cgroup_id_xchg()` atomically swaps one ID field; public `swap_cgroup_record()`, `swap_cgroup_clear()`, and `lookup_swap_cgroup_id()` operate on contiguous swap entries.
- Lifecycle: `swap_cgroup_swapon()` allocates a zeroed packed map with `vzalloc()` and publishes it under `swap_cgroup_mutex`; `swap_cgroup_swapoff()` detaches and frees it.
- Integration role: used by swap activation/deactivation (`swapfile.c`) and by swap charge/uncharge paths to persist memcg identity independently of the folio or swap cache.
- Risks/study notes: `swap_cgroup_clear()` assumes all entries in the cleared range share the same prior ID and asserts if they do not; per-entry updates are lockless/atomic once the map exists, so safety relies on higher-level swap-slot ownership rules.

## `sources/bpf-next/mm/swap_state.c`
- Purpose: implements swap cache lookup/mutation and swapin readahead policy, centered around `swap_space` as the pseudo-address_space for swapped folios.
- Important symbols: `swap_cache_get_folio()/has_folio()/get_shadow()` read cluster-local swap-table entries; `__swap_cache_add_folio()`, `__swap_cache_del_folio()`, and `__swap_cache_replace_folio()` are the low-level mutation primitives under cluster lock.
- Swapin path: `__swap_cache_prepare_and_add()` locks/charges a new folio, binds it to an entry, and adds it to the LRU; `swap_cache_alloc_folio()`, `swapin_folio()`, and `read_swap_cache_async()` are the main allocation/read entrypoints used during faults and readahead.
- Readahead policy: cluster-based readahead uses `page_cluster`; VMA-based readahead stores `(addr, window, hits)` in `vma->swap_readahead_info`; `swap_update_readahead()` increments hit stats when `PG_readahead` folios are consumed.
- Config/exports: `enable_vma_readahead` is a sysfs knob under `/sys/kernel/mm/swap/vma_ra_enabled`; `show_swap_cache_info()` exposes cache/free totals; `swap_space` disables writeback tags in init.
- Risks/study notes: large-folio swapin races intentionally fall back to order-0 by returning `NULL` on `-EEXIST`; correctness depends on swap-table count semantics from `swap_table.h`; VMA readahead walks PTEs opportunistically and skips entries if device refs cannot be acquired.

## `sources/bpf-next/mm/swap_table.h`
- Purpose: defines the encoded representation of a swap slot’s state inside per-cluster swap tables and the accessor helpers around that encoding.
- Encoding model: one atomic-long entry per swap slot, representing `NULL` (free), `shadow` (swapped out, optionally carrying workingset/memcg info), `PFN` (cached folio), reserved pointer form, or `SWP_TB_BAD`; top bits carry `SWAP_COUNT`.
- Important symbols: `SWAP_CACHE_PFN_BITS`, `SWP_TB_COUNT_BITS`, `SWP_TB_COUNT_MASK`, `SWP_TB_BAD`, and `SWAP_COUNT_SHIFT` determine the bit layout; `pfn_to_swp_tb()`, `shadow_to_swp_tb()`, `swp_tb_to_folio()`, `swp_tb_to_shadow()`, and `swp_tb_get_count()` are the main conversion helpers.
- Locking/accessors: `__swap_table_set()/xchg()/get()` require the cluster lock (or equivalent checked context); `swap_table_get()` is the RCU read-side accessor for lockless lookup paths.
- Integration role: this is the central wire format shared by `swap_state.c` and `swapfile.c`; swap-count semantics, cache presence tests, and bad-slot marking all depend on these helpers.
- Risks/study notes: the bit budget is architecture-dependent and guarded by `BUILD_BUG_ON`; shadow encoding deliberately reuses XArray value format; overflowed swap counts rely on external `extend_table` storage in `swapfile.c`, so `SWP_TB_COUNT_MAX` is not the real hard ceiling.

## `sources/bpf-next/mm/swapfile.c`
- Purpose: central swap-device manager covering swapon/swapoff, swap extent mapping, per-cluster allocation/free/reclaim, swap-count accounting, and swap-device lifetime/refcounting.
- Core state: global `swap_info[]`, `swap_active_head`, `swap_avail_head`, `nr_swap_pages`, `total_swap_pages`, and per-CPU `percpu_swap_cluster` caches drive allocation; `swap_lock` protects global device state, while each `swap_cluster_info` has its own lock and list membership flag.
- Allocation engine: clusters move across `FREE`, `NONFULL`, `FRAG`, `FULL`, and `DISCARD`; `cluster_alloc_swap_entry()`, `swap_alloc_fast()`, and `swap_alloc_slow()` place folios or hibernation slots; `folio_alloc_swap()`, `folio_dup_swap()`, `folio_put_swap()`, and `folio_free_swap()` are the high-level folio-facing APIs.
- Swap-table/count handling: `__swap_cluster_free_entries()`, `swap_put_entries_cluster()`, and `swap_dup_entries_cluster()` update the encoded count plus optional `extend_table` overflow state; reclaim helpers opportunistically drop clean swapcache when counts hit zero.
- Activation/lifetime: `swapon` parses the header, builds extents, sets up cluster tables and swap cgroup/zeromap state, decides SSD/discard flags, then `enable_swap_info()` resurrects `percpu_ref` users and exposes the device; `swapoff` removes the device from allocation, forces `try_to_unuse()`, kills refs, flushes work/percpu caches, and frees all metadata.
- Integration role: this file is the backend for the interfaces declared in `swap.h`; `swap_state.c` depends on its device refs, count rules, and cluster tables, while memcg/zswap/hibernation/procfs all hook in here.
- Risks/study notes: lock ordering and lifetime rules are the hardest part of this subset; `SWP_WRITEOK`, `SWAP_USAGE_OFFLIST_BIT`, RCU, and `percpu_ref` jointly prevent swapoff races; reclaim paths intentionally drop cluster locks and must revalidate usability; discard and full-cluster reclaim add asynchronous state transitions that are easy to misread.

## `sources/bpf-next/mm/tests/lazy_mmu_mode_kunit.c`
- Purpose: KUnit coverage for the lazy-MMU-mode state machine exported from page-table code.
- Test scope: `lazy_mmu_mode_active()` checks basic enable/disable, nested enable nesting, pause/resume semantics, and verifies that operations inside a paused section do not reactivate the mode.
- Important symbols: `is_lazy_mmu_mode_active()`, `lazy_mmu_mode_enable()`, `lazy_mmu_mode_disable()`, `lazy_mmu_mode_pause()`, and `lazy_mmu_mode_resume()`; `MODULE_IMPORT_NS("EXPORTED_FOR_KUNIT_TESTING")` signals the test depends on symbols exported specifically for KUnit.
- Integration role: this is a narrow behavioral regression test for MMU batching state, not a functional paging test.
- Risks/study notes: coverage is intentionally minimal and single-threaded; it does not exercise arch-specific hooks, interrupt/preemption interactions, or misuse cases like unmatched disable/resume calls.

## `sources/bpf-next/mm/truncate.c`
- Purpose: provides the generic page-cache truncation and invalidation machinery used by filesystems when shrinking files, punching holes, evicting inodes, or invalidating cached data.
- Important symbols: `truncate_inode_pages_range()` is the main range truncation engine; `truncate_inode_partial_folio()` handles boundary folios and large-folio splitting; `invalidate_inode_pages2_range()` is the stronger invalidate path that can unmap and launder folios; `truncate_pagecache*()` and `truncate_setsize()` are the filesystem-facing wrappers.
- Exceptional/XArray handling: `clear_shadow_entries()` removes workingset shadow entries; `truncate_folio_batch_exceptionals()` strips non-folio entries and has special DAX/shmem behavior; many loops use `find_get_entries()` / `find_lock_entries()` and then post-filter exceptionals.
- Integration role: filesystem `a_ops` hooks (`invalidate_folio`, `launder_folio`, `free_folio`) are invoked here; rmap/unmap helpers ensure page tables stop referencing truncated data; `pagecache_isize_extended()` handles post-EOF cleanup after file growth.
- Large-folio behavior: partial truncation zeroes the affected range, invalidates private state, and then tries `try_folio_split_to_order()`; if split fails, it may unmap to force PTE refaults and can return `false` to avoid incorrectly dropping an unsplit folio.
- Risks/study notes: this code deliberately uses multi-pass scans because the page cache/XArray is observed locklessly; DAX exceptional handling differs from normal/shmem; the “double `unmap_mapping_range()`” in `truncate_pagecache()` is a correctness detail for COW races, not just an optimization.
