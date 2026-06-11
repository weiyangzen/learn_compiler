# Research: sources/bpf-next/drivers/infiniband/hw/irdma/pble.h

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/pble.h`
- Purpose: declares PBLE constants, allocation levels, chunk metadata, allocator state, and PBLE public APIs.
- Important symbols: `enum irdma_pble_level`, `struct irdma_pble_alloc`, `struct irdma_chunk`, `struct irdma_hmc_pble_rsrc`, and helper structs `sd_pd_idx` / `irdma_add_page_info`.
- Configuration constants: `PBLE_PER_PAGE`, `PBLE_SHIFT`, `HMC_PAGED_BP_SHIFT`, `PBLE_512_SHIFT` define PBLE geometry and chunk math.
- Dependencies: consumed by `pble.c` and by callers needing PBLE handles such as AEQ virtual mapping in `hw.c`.
- Integration role: the struct layout here is the contract for both PBLE PRM bookkeeping and higher-level users that need FPM indices or page lists.
- Risks/study notes: `enum irdma_alloc_type` names direct backing as `PBLE_SD_CONTIGOUS` (typo preserved in API). `struct irdma_hmc_pble_rsrc` exposes many debug counters that are useful when tracing allocator behavior.
