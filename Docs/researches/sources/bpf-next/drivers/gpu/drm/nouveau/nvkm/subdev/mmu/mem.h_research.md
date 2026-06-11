# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/mem.h

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/mem.h`
Purpose/role: private declarations for generic/system and generation-specific memory alloc/map helpers. Important symbols: `nvkm_mem_new_type()`, `nvkm_mem_map_host()`, `nv04/nv50/gf100_mem_{new,map}` prototypes. Dependencies: `priv.h`. Risks/study notes: simple dispatch header tying MMU backend descriptors to allocator implementations.
