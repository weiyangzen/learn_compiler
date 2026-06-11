# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_dmem.c

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_dmem.c`
Implements Nouveau device-private memory for SVM/HMM: allocation of VRAM-backed `MEMORY_DEVICE_PRIVATE` pages, migration between system RAM and VRAM, suspend/resume pin handling, and teardown eviction. Core state lives in `struct nouveau_dmem`, `nouveau_dmem_chunk`, and `nouveau_dmem_migrate`; important constants are `DMEM_CHUNK_SIZE`, `DMEM_CHUNK_NPAGES`, and `NR_CHUNKS`, which shape chunk granularity and free-page pools.

The code depends heavily on Linux HMM/migration APIs (`migrate_vma_*`, `migrate_device_*`, `dev_pagemap`, folios), Nouveau BO/channel/fence helpers, and NVIF copy-engine programming. `nvc0b5_migrate_copy()` and `nvc0b5_migrate_clear()` emit DMA copy/clear commands for Pascal+ copy engines; `nouveau_dmem_migrate_init()` gates the feature on supported DMA classes and `nouveau_dmem_init()` further gates it on Pascal-or-newer families.

Integration role: this is the VRAM side of unified virtual memory. `nouveau_dmem_migrate_vma()` moves CPU pages into VRAM and updates SVM PFN maps via `nouveau_pfns_map()`, while `nouveau_dmem_migrate_to_ram()` handles CPU faults on device-private pages and copies data back to system memory. `nouveau_dmem_suspend()`/`resume()` and `nouveau_dmem_fini()` hook into broader DRM lifecycle.

Risks/study notes: the file contains multiple `FIXME`s, including chunk reclaim, channel-idle synchronization, and better CPU-fault heuristics. `nouveau_dmem_chunk_alloc()` appears suspicious: it loops `for (i = 0; i < NR_CHUNKS; i++)` after allocating one chunk-sized `pagemap`, which is worth checking against expected PFN range usage. Error handling is mixed between `VM_FAULT_*`, `-EIO`, and `WARN_ON`, so failure paths during migration/teardown deserve careful tracing.
