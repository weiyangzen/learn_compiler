# Research: sources/bpf-next/drivers/staging/media/atomisp/include/mmu/isp_mmu.h

Source group: `group-003319-cffd7cfeda81`
Grouped report: `Docs/researches/groups/group-003319-cffd7cfeda81_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/include/mmu/isp_mmu.h`
- Purpose: generic two-level ISP MMU interface and address-layout definition used by AtomISP memory management.
- Important symbols/configuration: page and page-table geometry (`ISP_PAGE_SIZE`, `ISP_L1PT_PTES`, `ISP_L2PT_PTES`), conversion macros (`ISP_PTR_TO_L1_IDX`, `size_to_pgnr_ceil`), `struct isp_mmu_client` callback table for hardware-specific MMU operations, and API entry points `isp_mmu_init`, `isp_mmu_map`, `isp_mmu_unmap`, `isp_mmu_flush_tlb_*`.
- Dependencies: standard kernel types/mutexes plus whatever hardware backend provides an `isp_mmu_client`.
- Integration role: HMM/BO code depends on this layer to turn page-backed BOs into ISP-visible virtual mappings; platform MMU backends plug in through the callback struct.
- Risks and study notes: comments explicitly say map/unmap do not flush the TLB, so callers must not forget a flush; virtual addresses and sizes are `unsigned int`, matching the 2 GB VM design; the `ISP_PT_TO_VIRT` macro is written as a `do { ... } while (0)` block with no output target, so it appears unusable as a normal expression and is worth checking in implementation code.
