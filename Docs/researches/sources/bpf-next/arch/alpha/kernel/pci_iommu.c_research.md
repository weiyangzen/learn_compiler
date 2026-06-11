# Research: sources/bpf-next/arch/alpha/kernel/pci_iommu.c

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/pci_iommu.c`
Purpose: Alpha DMA mapping backend using direct-map windows, optional DAC, and software-managed SG/IOMMU arenas.
Important symbols: `struct pci_iommu_arena` helpers (`iommu_arena_new*`, `iommu_arena_alloc/free/find_pages`), `pci_map_single_1`, `alpha_pci_map_phys`, `alpha_pci_unmap_phys`, `alpha_pci_map_sg`, `alpha_pci_supported`, exported `alpha_pci_ops`.
Dependencies/integration: relies on machine-vector TBI hook `alpha_mv.mv_pci_tbi`, hose SG arenas (`sg_pci`, `sg_isa`), Linux DMA-map framework, and Alpha direct-map globals.
Risks/study notes: allocator uses `IOMMU_INVALID_PTE`/`IOMMU_RESERVED_PTE` sentinels and flush-on-wrap behavior; direct-map, DAC, and SG fallbacks are layered carefully; `alpha_pci_free_coherent` dereferences `&pdev->dev` after `alpha_gendev_to_pci`, which is a visible null-risk if that helper returns `NULL`.
