# Research: sources/bpf-next/drivers/iommu/mtk_iommu_v1.c

Source group: `group-002054-acea5ef15cdd`
Grouped report: `Docs/researches/groups/group-002054-acea5ef15cdd_research.md`

## `sources/bpf-next/drivers/iommu/mtk_iommu_v1.c`
- Purpose: older MediaTek “m4u v1” driver for MT2701-class hardware with a single 4GB IOVA space, a manually managed 4MB page table, and simpler fault/TLB handling.
- Important symbols: `struct mtk_iommu_v1_domain` owns a coherent page-table buffer (`pgt_va/pgt_pa`) instead of using generic `io-pgtable`; `mtk_iommu_v1_create_mapping()` sets up a legacy ARM DMA-IOMMU mapping shared by clients.
- Mapping model: only 4KB pages are supported (`MT2701_IOMMU_PAGE_SIZE`); `map()` writes raw PTE words with `F_DESC_VALID | F_DESC_NONSEC`; `unmap()` zeroes PTEs directly; `iova_to_phys()` reads the software page table without hardware walk.
- TLB/fault path: `mtk_iommu_v1_tlb_flush_range()` issues range invalidation and polls `REG_MMU_CPE_DONE`; ISR decodes larb/port from the interrupt ID, reports faults as reads only, clears the interrupt, and flushes all.
- Device integration: `probe_device()` parses every `iommus` phandle itself, creates the shared ARM mapping, and links consumers to one larb supplier. `attach_device()` only enables ports if the domain matches the internally created ARM mapping domain.
- Dependencies/integration: depends on ARM DMA-IOMMU glue for normal client use, component binding to larbs, and direct register programming. It does not use `io-pgtable`.
- Risks: one global domain per hardware instance means all attached clients share one address space. `map()` partially succeeds until it finds an occupied PTE and then returns `-EEXIST` with `*mapped` set, so callers must handle short maps carefully. On non-ARM builds, the fallback `dma_iommu_mapping` stub is minimal.
- Study notes: this is an older, more ad hoc implementation than `mtk_iommu.c`; comparing the two shows the migration from custom page tables to generic `io-pgtable` and richer topology handling.
