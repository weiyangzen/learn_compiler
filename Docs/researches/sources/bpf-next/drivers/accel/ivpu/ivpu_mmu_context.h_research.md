# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_mmu_context.h

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_mmu_context.h`
- Purpose: declares per-context MMU/page-table data structures and mapping/address-allocation APIs.
- Important symbols: `IVPU_MMU_PGTABLE_ENTRIES` is 512; `struct ivpu_mmu_pgtable` stores sparse pointer trees plus root DMA address; `struct ivpu_mmu_context` combines a mutex, DRM allocator, pgtable, CD-valid flag, and SSID.
- Dependencies: includes `drm_mm.h`; callers need SG-table and range definitions from other headers.
- Integration role: public contract between BO/memory code and low-level MMU programming.
- Risks: triple-pointer layout is memory-heavy and easy to misuse without disciplined init/fini.
- Study notes: exported APIs separate allocator operations (`insert_node/remove_node`) from DMA mapping operations.
