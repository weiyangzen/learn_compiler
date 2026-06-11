# Research: sources/bpf-next/drivers/iommu/omap-iopgtable.h

Source group: `group-002055-1880287c6ed9`
Grouped report: `Docs/researches/groups/group-002055-1880287c6ed9_research.md`

## `sources/bpf-next/drivers/iommu/omap-iopgtable.h`
- Purpose: defines OMAP software page-table geometry and descriptor-format helpers for L1/L2 entries and IOVA translation.
- Important symbols: shifts/masks for `IOPGD`, `IOPTE`, `IOSECTION`, `IOSUPER`, `IOLARGE`; descriptor tags `IOPGD_TABLE/SECTION/SUPER`, `IOPTE_SMALL/LARGE`; indexing helpers `iopgd_index`, `iopte_index`, `iopgd_offset`, `iopte_offset`.
- Dependencies: minimal header, only bitops plus architecture memory helpers used via macros such as `phys_to_virt`.
- Integration role: consumed by `omap-iommu.c` to allocate, populate, clear, and walk OMAP two-level page tables.
- Risks: `iopgd_page_vaddr()` assumes page-table physical memory is directly CPU-addressable with `phys_to_virt`; this matches the `.c` file’s strong assumption that DMA and physical addresses are identical.
- Study notes: `omap_iommu_translate()` is a simple mask/splice helper reused by `iova_to_phys`; large/super mappings are represented by repeating the same descriptor across 16 adjacent entries.
