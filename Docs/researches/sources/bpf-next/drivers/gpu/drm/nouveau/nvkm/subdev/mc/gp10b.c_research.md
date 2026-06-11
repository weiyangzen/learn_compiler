# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/gp10b.c

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/gp10b.c`
Purpose/role: GP10B MC variant with custom init enabling everything and taking blocks out of ELPG. Important symbols: `gp10b_mc_init()`, `gp10b_mc` table, `gp10b_mc_new()`. Dependencies: reuses `gp100_mc_intr`, `gp100_mc_intrs`, `gk104_mc_reset`, `nv04_mc_device`. Risks/study notes: SoC power-management register `0x00020c` is the key delta.
