# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/priv.h

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/priv.h`
Purpose/role: private MMU backend contract and page-table cache data structures. Important symbols: `struct nvkm_mmu_func`, `struct nvkm_mmu_pt`, constructor/new prototypes, kind-table helpers, `r535_mmu_new()`. Dependencies: public `subdev/mmu.h`. Risks/study notes: `.mem`, `.vmm`, `.kind`, and optional `.promote_vmm` define the extensibility surface used by all backend descriptors.
