# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/memnv04.c

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/memnv04.c`
Purpose/role: NV04-era VRAM memory allocation and direct BAR1 address calculation without VMA allocation. Important symbols: `nv04_mem_map()`, `nv04_mem_new()`. Dependencies: `core/memory.h`, `subdev/fb.h`, `nvif/if000b.h`. Risks/study notes: returns `*pvma = ERR_PTR(-ENODEV)` to signal “mapped by fixed BAR address, no VMA object”; consumers must tolerate that convention.
