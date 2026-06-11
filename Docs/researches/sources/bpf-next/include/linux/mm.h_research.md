# Research: sources/bpf-next/include/linux/mm.h

Source group: `group-003786-b4fa12b933ec`
Grouped report: `Docs/researches/groups/group-003786-b4fa12b933ec_research.md`

## `sources/bpf-next/include/linux/mm.h`
- Purpose: the primary core-MM public header. It defines MM/VMA flags, page-fault structures and ops, folio/page helpers, pinning/refcount rules, page-table allocation helpers, mapping/unmapping APIs, and a large amount of configuration-dependent inline behavior.
- Important symbols/configuration: `_totalram_pages` helpers; `mm_zero_struct_page()` size-specialized clearing; the new typed `vma_flag_t`/`vma_flags_t` bitmap machinery and legacy `VM_*` bridges; `struct vm_fault`; `struct vm_operations_struct`; VMA iterator helpers; folio/page refcount, mapcount, pinning, and DMA-pin tests; GUP APIs; mmap/remap helpers; pagetable alloc/free/lock helpers; debug-pagealloc, memory-failure, and vmemmap interfaces.
- Dependencies: this is a nexus header pulling in most MM, scheduler, page-table, slab, cache, NUMA, and arch headers. Many visible helpers only make sense with types/macros from those includes (`folio`, maple tree, pgtable, userfaultfd, memcg, KASAN, etc.).
- Integration role: it is the contract layer between generic MM, arch page-table code, filesystems, drivers doing mmap/PFN remap/GUP, memory hotplug, debug tooling, and performance-sensitive inline page/folio operations.
- Risks: extremely configuration-sensitive. Many semantics change under `CONFIG_MMU`, `CONFIG_NUMA_BALANCING`, `CONFIG_DEBUG_PAGEALLOC`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_SPLIT_PTE_PTLOCKS`, and others. The typed VMA flag system coexists with legacy `vm_flags`, so mixed usage must preserve locking and conversion rules. Many helpers are safe only under stated locking/refcount assumptions.
- Study notes: read in slices rather than linearly: VMA flags and locking first, then `vm_fault`/`vm_operations_struct`, then folio refcount/mapcount/pinning helpers, then mmap/GUP interfaces, then pagetable allocation/locking. This file is as much about invariants and concurrency contracts as about APIs.
- ABI/binary-tooling angle: while not a stable userspace ABI, many structs and inline layouts are cross-subsystem contracts. Changes here can alter inlining, locking, page-table accounting, and memory-management behavior in subtle ways.
