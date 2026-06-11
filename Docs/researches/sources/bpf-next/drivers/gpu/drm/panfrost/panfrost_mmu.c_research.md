# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_mmu.c

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_mmu.c`
- Purpose: Panfrost GPU MMU context management, page-table configuration, address-space assignment, fault handling, lazy heap mapping, and MMU IRQ handling.
- Important symbols/config: supports `ARM_MALI_LPAE` and forced `ARM_64_LPAE_S1`; `panfrost_mmu_ctx_create()` builds a 32 MB..4 GB DRM MM allocator and io-pgtable; `panfrost_mmu_as_get()` assigns/reclaims hardware ASIDs with LRU; MMU IRQ thread decodes faults and can resolve heap page faults by allocating/mapping 2 MB chunks in `panfrost_mmu_map_fault_addr()`.
- Dependencies/integration/risks/study: deeply coupled with GEM objects/mappings, PM runtime, GPU reset, and issue-feature handling; risks are high: AS lifetime, lock ordering, partial map/unmap correctness, and heap fault path assumptions around 2 MB granularity and shmem folio population.
