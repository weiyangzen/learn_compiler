# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/gp10b.c

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/gp10b.c`
Purpose/role: GP10B/Tegra MMU descriptor mirroring GP100 but with Tegra VMM constructor and GM20B fallback. Important symbols: `gp10b_mmu`, `gp10b_mmu_new()`. Dependencies: `core/option.h`, `gf100_mem_map`, `gp10b_vmm_new`, `gm20b_mmu_new`. Risks/study notes: same `GP100MmuLayout` option affects SoC path too.
