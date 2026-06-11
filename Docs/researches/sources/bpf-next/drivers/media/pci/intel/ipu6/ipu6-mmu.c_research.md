# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-mmu.c

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-mmu.c`
- Purpose: software page-table manager and hardware init path for IPU6 MMUs, including TLB invalidation, dummy/trash mappings, IOVA allocation, and map/unmap helpers.
- Key symbols/config: two-level 4K page-table layout is defined by `ISP_L1PT_*`/`ISP_L2PT_*`; `tlb_invalidate()` contains a hardware workaround hook via `insert_read_before_invalidate`; `allocate_trash_buffer()` reserves an 8 MB IOVA range all pointing to one page for MMU-v2 cache/TLB eviction behavior.
- Dependencies/integration/risks: depends on Linux DMA/IOMMU IOVA helpers and platform MMU descriptors from `ipu6.h`; mapping paths flush cachelines for page-table coherence and hold `mmu_info->lock` while editing; cleanup order is subtle because some L2 pages are DMA-mapped lazily and `ipu6_mmu_destroy()` must unwind both IOVA state and child DMA mappings correctly.
