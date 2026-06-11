# Research: sources/bpf-next/mm/memory.c

Source group: `group-004008-2aaf90dfc61e`
Grouped report: `Docs/researches/groups/group-004008-2aaf90dfc61e_research.md`

## `sources/bpf-next/mm/memory.c`

This file is a central Linux MM implementation unit for user page-table lifecycle and fault handling. In the visible portion it covers: page-table allocation/free (`free_pgd_range()`, `free_pgtables()`, `__p4d_alloc()`/`__pud_alloc()`/`__pmd_alloc()`/`__pte_alloc()`), fork-time page-table copying (`copy_page_range()` and lower walkers), unmapping/zapping (`unmap_vmas()`, `zap_vma_range*()`, `unmap_mapping_*()`), driver/user mappings (`vm_insert_page[s]()`, `vmf_insert_pfn[_prot]()`, `remap_pfn_range()`, `vm_iomap_memory()`), remote memory access (`access_remote_vm()`, `copy_remote_vm_str()`), and the main page-fault engine (`handle_mm_fault()` through `__handle_mm_fault()`, `handle_pte_fault()`, `do_anonymous_page()`, `do_swap_page()`, `do_fault()`, `do_wp_page()`, NUMA/THP paths).

Important symbols and configuration:
- Address-space randomization is surfaced via `randomize_va_space`, `mmu_sysctl_table`, `init_mm_sysctl()`, and boot param handler `disable_randmaps()`.
- Normal-vs-special mapping classification is concentrated in `__vm_normal_page()` and wrappers `vm_normal_page()`, `vm_normal_folio()`, plus PMD/PUD variants under `CONFIG_PGTABLE_HAS_HUGE_LEAVES`; this logic is sensitive to `CONFIG_ARCH_HAS_PTE_SPECIAL`, `CONFIG_FIND_NORMAL_PAGE`, `VM_PFNMAP`, `VM_MIXEDMAP`, zero PFNs, and `highest_memmap_pfn`.
- Fault behavior branches heavily on config/features: transparent huge pages (`CONFIG_TRANSPARENT_HUGEPAGE`), huge leaves, per-VMA locking (`CONFIG_PER_VMA_LOCK`), BPF syscall support (`CONFIG_BPF_SYSCALL`), debugfs (`fault_around_bytes`), split PT locks, NUMA balancing, and PFN tracking (`__HAVE_PFNMAP_TRACKING`).
- Userfaultfd state is threaded through many paths: `vmf_orig_pte_uffd_wp()`, marker preservation during zap/copy, write-protect restoration, and missing-fault delivery.

Dependencies and integration role:
- Depends broadly on core MM, rmap, swap, memcg, hugepage/THP, MMU notifier, KSM, NUMA balancing, DAX/FSDAX, page-table arch hooks, and tracing/perf infrastructure.
- Sits at the convergence point between filesystem-backed faults (`vm_ops->fault`, `map_pages`, `page_mkwrite`), anonymous memory, swap, device-private/exclusive memory, and architecture-specific page-table/TLB semantics.
- Driver-facing APIs here (`vm_insert_page`, `vm_map_pages`, `vmf_insert_pfn`, `remap_pfn_range`, `vm_iomap_memory`) are the bridge from kernel-owned pages/PFNs into userspace VMAs, with VMA flag discipline enforced locally.
- MMU notifier calls wrap permission downgrades, COW replacement, reaping, and unmapping, showing this file’s role in keeping secondary MMUs/devices coherent.

Key risks and subtle areas:
- Concurrency is the dominant risk: many paths intentionally drop/reacquire PTL or mmap/VMA locks, then revalidate with `pte_same()`/`vmf_pte_changed()`. Missing a recheck would be correctness-critical.
- PTE/swap/device-marker state machines are intricate. `copy_nonpresent_pte()`, `zap_nonpresent_ptes()`, `handle_pte_marker()`, and `do_swap_page()` must distinguish swap, migration, device-private, device-exclusive, uffd markers, guard markers, poison, and hwpoison entries correctly.
- COW/write-fault paths rely on exact ordering between PTE clearing, TLB invalidation, rmap updates, and ref/map counts (`wp_page_copy()`, `wp_page_reuse()`, `do_wp_page()`); comments explicitly call out race hazards.
- THP/large-folio optimizations are opportunistic and guarded by fallback paths. Functions like `copy_present_ptes()`, `zap_present_ptes()`, `alloc_swap_folio()`, `alloc_anon_folio()`, `finish_fault()`, `do_set_pmd()` add batching/performance but increase boundary-condition complexity.
- Driver mapping helpers enforce strong invariants: `VM_PFNMAP` vs `VM_MIXEDMAP`, COW exclusion for PFNMAP, zero-page restrictions, cachemode tracking, and rollback-on-partial-remap in `remap_pfn_range_notrack()`.

Study notes:
- Read this file as several vertical slices, not linearly: `free_*` walkers, fork copy walkers, zap/unmap walkers, driver mapping helpers, then fault handlers.
- The main control path for normal faults is `handle_mm_fault()` → `__handle_mm_fault()` → huge-page checks or `handle_pte_fault()` → one of `do_pte_missing()` / `do_swap_page()` / `do_numa_page()` / access-bit fast path / `do_wp_page()`.
- For fork behavior, the critical chain is `copy_page_range()` → `copy_p4d/pud/pmd/pte_range()` → `copy_nonpresent_pte()` or `copy_present_ptes()`.
- For unmapping, follow `unmap_vmas()` / `zap_vma_range_batched()` → `__zap_vma_range()` → `zap_p4d/pud/pmd/pte_range()` and watch where RSS, rmap, TLB batching, and uffd markers are updated.
- For driver APIs, compare page-backed insertion (`vm_insert_page[s]`) with PFN-backed insertion/remap (`vmf_insert_pfn*`, `remap_pfn_range()`) because the lifetime/refcount rules differ materially.
