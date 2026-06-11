# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/base.c

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/base.c`
Purpose/role: generic MMU core covering page-table caching/suballocation, heap/type discovery, optional global VMM creation, and subdev lifecycle. Important symbols: `nvkm_mmu_pt{c,p}_{get,put}`, `nvkm_mmu_type()/heap()/host()/vram()`, `nvkm_mmu_ctor()`, `nvkm_mmu_new_()`, base oneinit/init/dtor. Dependencies: `ummu.h`, `vmm.h`, BAR/FB subdevs, `nvkm_memory_new`, `nvkm_vmm_new`. Risks/study notes: PT cache heuristics (`refs < 8`), sub-allocated PT logic for small-align LPTs, and memory-type ordering materially affect performance/behavior.
