# Research: sources/bpf-next/mm/memblock.c

Source group: `group-004005-2100a33726e2`
Grouped report: `Docs/researches/groups/group-004005-2100a33726e2_research.md`

## `sources/bpf-next/mm/memblock.c`

Purpose: early-boot physical memory region manager for the kernel before the normal page allocator is usable. It owns the `memblock.memory`, `memblock.reserved`, and optionally `physmem` region sets, supports allocation/free/reservation, region splitting/merging, NUMA tagging, boot-time limits/caps, and eventual handoff of free pages to the buddy allocator.

Important symbols/configuration: `struct memblock memblock`, `struct memblock_type physmem`, `memblock_add_range()`, `memblock_remove_range()`, `memblock_isolate_range()`, `memblock_merge_regions()`, `memblock_alloc_range_nid()`, `memblock_alloc_internal()`, `__next_mem_range()` / `__next_mem_range_rev()`, `memblock_free_all()`, `memblock_discard()`. Behavior is heavily shaped by `CONFIG_NUMA`, `CONFIG_ARCH_KEEP_MEMBLOCK`, `CONFIG_HAVE_MEMBLOCK_PHYS_MAP`, `CONFIG_MEMBLOCK_KHO_SCRATCH`, `CONFIG_KEXEC_HANDOVER`, `CONFIG_DEBUG_FS`, `CONFIG_DEFERRED_STRUCT_PAGE_INIT`, `CONFIG_SPARSEMEM`, `CONFIG_HIGHMEM`. Boot params `memblock=debug` and `reserve_mem=` add runtime control.

Dependencies: uses low-level MM/page APIs (`struct page`, PFN helpers, `free_reserved_page`, `page_counter`-adjacent concepts), kmemleak hooks, debugfs/seq_file, FDT/libfdt for KEXEC handover, and architecture helpers like `accept_memory()`, `__pa/__va`, `early_pfn_to_nid()`. Iteration relies on memblock macros and region-node/flag helpers from headers/internal code not shown here.

Integration role: foundational boot memory substrate. Architecture setup populates memory via `memblock_add*()`, subsystems reserve/allocate boot memory through memblock APIs, NOMAP/hotplug/mirror/KHO flags influence later mapping and allocation policy, and `memblock_free_all()` releases remaining free ranges into the normal allocator. The `reserve_mem=` path additionally creates named reservations that can be debugfs-exposed, explicitly released, or preserved/revived across kexec handover via an FDT subtree.

Risks: region-array resizing is delicate and can panic if enabled too early; many operations depend on sorted, non-overlapping/mergeable invariants; allocation policy silently changes with mirror/KHO flags and bottom-up/top-down mode; several paths behave differently once `slab_is_available()` becomes true; KHO/revive paths assume exact size/alignment/FDT compatibility; `reserve_mem` has a hard table limit of 8 entries and relies on names as unique keys.

Study notes: the core mental model is “memory minus reserved, filtered by flags/node, then searched in address order or reverse order.” The most important algorithms are range insertion/splitting/merging, dual-index free-range iteration against exclusions, and the transition from boot bookkeeping to real pages in `memmap_init_reserved_pages()` plus `memblock_free_all()`. If revisiting this file, follow the lifecycle in this order: static initialization, add/reserve/remove, find/alloc, iterator helpers, page-init/freeing, then optional KHO/debugfs paths.
