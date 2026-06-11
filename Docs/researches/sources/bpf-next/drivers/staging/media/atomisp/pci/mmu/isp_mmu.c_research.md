# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/mmu/isp_mmu.c

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/mmu/isp_mmu.c`
Core ISP MMU mapping implementation. It allocates uncached page tables with `GFP_DMA32`, builds two-level page tables (`mmu_l1_map`, `mmu_l2_map`), tracks L2 refcounts, unmaps/free tables, and initializes/exits `struct isp_mmu` with driver callbacks for PTE translation and TLB flush. Dependencies include Linux memory APIs, x86 cache-attribute helpers, and driver callbacks from `isp_mmu_client`. Risks: error unwinding is manual and subtle, `free_mmu_map()` derives page count from masked addresses, and `isp_mmu_exit()` frees tables but does not visibly invalidate `mmu->l1_pte`.
