# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/memgf100.c

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/memgf100.c`
Purpose/role: GF100+ VRAM allocation and BAR1 mapping helpers for user memory objects. Important symbols: `gf100_mem_map()` builds `gf100_vmm_map_v0` and BAR1 VMA; `gf100_mem_new()` selects normal vs mixed RAM heap and honors `contig`. Dependencies: `core/memory.h`, BAR/FB subdevs, NVIF `if900b/if900d` structs. Risks/study notes: mapping path leaks intent that BAR1 mapping is the user-visible IO exposure; heap choice depends on `NVKM_MEM_DISP|COMP` flags.
