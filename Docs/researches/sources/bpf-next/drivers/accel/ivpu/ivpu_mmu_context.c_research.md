# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_mmu_context.c

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_mmu_context.c`
- Purpose: software page-table manager for IVPU virtual address spaces, including multi-level page-table allocation, SGT mapping/unmapping, read-only transitions, and address-space allocation via `drm_mm`.
- Important symbols: `ivpu_pgtable_alloc_page()` creates WC-mapped page-table pages and DMA maps them; `ivpu_mmu_context_map_sgt()` walks DMA SG entries into 4-level tables; contiguous 64K mapping uses `IVPU_MMU_ENTRY_FLAG_CONT`; `ivpu_mmu_context_set_pages_ro()` splits contiguous mappings as needed before setting RO bits.
- Dependencies: depends on global MMU control (`ivpu_mmu_cd_set/clear`, `ivpu_mmu_invalidate_tlb`), hardware ranges from `vdev->hw`, and DRM MM.
- Integration role: per-context virtual memory backend for BO placement and access control; reserved/global contexts are special-cased during init/fini.
- Risks: page-table tree uses several nested pointer arrays with manual cleanup, making partial-allocation failure paths important; SG size accounting must exactly match BO size; RO conversion can fragment former 64K contiguous mappings; unmap does not reclaim empty intermediate tables.
- Study notes: context id 0 gets runtime/shave range, nonzero contexts get broader user/dma range; reserved context pre-installs an empty root page table and context descriptor so faults route predictably.
