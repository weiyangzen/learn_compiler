# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/memnv50.c

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/memnv50.c`
Purpose/role: NV50 VRAM memory allocation and BAR1 VMM mapping helpers with compression/bank-swizzle parameters. Important symbols: `nv50_mem_map()`, `nv50_mem_new()`. Dependencies: BAR/FB subdevs, NVIF `if500b/if500d`. Risks/study notes: `bankswz` selects allocator type `0x02`; unlike GF100 path, `comp` is passed via map args rather than heap selection.
