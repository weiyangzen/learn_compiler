# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/gm20b.c

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/gm20b.c`
Purpose/role: GM20B/Tegra counterpart to GM200, again selecting fixed vs normal VMM layout. Important symbols: `gm20b_mmu`, `gm20b_mmu_fixed`, `gm20b_mmu_new()`. Dependencies: `subdev/fb.h`, `gf100_mem_map`, `gm200_mmu_kind`, `gm20b_vmm_new{,_fixed}`. Risks/study notes: like `gk20a`, allocation hook is absent and only user mapping is exposed.
