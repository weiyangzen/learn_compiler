# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/umem.c

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/umem.c`
Purpose/role: user-facing memory object wrapper exposing MMU allocations to clients and supporting host VA or BAR1 IO mapping/unmapping. Important symbols: `nvkm_umem_search()`, `nvkm_umem_{map,unmap,new,dtor}`, `nvkm_object_func nvkm_umem`. Dependencies: client/object core, `core/memory.h`, BAR helpers, `nvkm_mem_map_host()`, MMU backend `.mem.umap`. Risks/study notes: mapping semantics differ by memory type; VRAM/kind mappings use IO handles while host mappings can return direct VA, and `ERR_PTR(-ENODEV)` BAR conventions from older backends must be handled carefully.
