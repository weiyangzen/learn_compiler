# Research: sources/bpf-next/mm/hmm.c

Source group: `group-003998-d2ae324aec4a`
Grouped report: `Docs/researches/groups/group-003998-d2ae324aec4a_research.md`

## `sources/bpf-next/mm/hmm.c`
- Purpose: HMM page-table snapshot/fault engine plus DMA mapping helpers for heterogeneous memory users tracking CPU mappings and mapping PFNs for devices.
- Important symbols: `hmm_range_fault()` is the top-level walker; `hmm_vma_walk_hole()`, `hmm_vma_walk_pmd()`, `hmm_vma_handle_pte()`, and related helpers fill `range->hmm_pfns[]` or trigger faults; `hmm_pte_need_fault()` / `hmm_range_need_fault()` merge per-page requests with range defaults; `hmm_dma_map_alloc/free()`, `hmm_dma_map_pfn()`, and `hmm_dma_unmap_pfn()` manage DMA-visible mappings for HMM PFNs.
- Configuration/dependencies: tied to `walk_page_range()`, `handle_mm_fault()`, softleaf/swap/device-private encodings, hugetlb/THP, `mmu_interval_notifier`, DMA/IOMMU APIs, and PCI P2PDMA. `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_HAVE_ARCH_TRANSPARENT_HUGEPAGE_PUD`, `CONFIG_HUGETLB_PAGE`, and `CONFIG_ARCH_ENABLE_THP_MIGRATION` change the walk behavior materially.
- Integration role: this is the bridge between CPU virtual memory state and device drivers that need a coherent PFN view, including device-private memory ownership checks and optional DMA address creation.
- Risks: `-EBUSY` is a normal retry signal and can leave `hmm_pfns[]` partially rewritten; unsupported VMAs (`VM_IO`, `VM_PFNMAP`, unreadable mappings) are hard failures for faulting requests; device-private entries are only surfaced directly when `pgmap->owner` matches `range->dev_private_owner`; DMA helpers reject devices needing sync or limited addressing and have special cases for P2P bus addresses that bypass normal unmap.
- Study notes: first follow the PFN fill path (`hmm_range_fault` -> walker callbacks -> per-PTE/PMD handlers), then read the DMA helpers separately. The key abstraction is that `hmm_pfns[]` is both input and output: request bits come in, PFN/state bits come out, while `HMM_PFN_INOUT_FLAGS` are preserved across the transform.
