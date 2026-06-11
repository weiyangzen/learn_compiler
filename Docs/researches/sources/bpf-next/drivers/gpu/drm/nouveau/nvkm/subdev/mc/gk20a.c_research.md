# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/gk20a.c

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/gk20a.c`
Purpose/role: GK20A MC backend that simply reuses GK104 interrupt/reset definitions with Tegra-compatible constructor selection. Important symbols: `gk20a_mc` table, `gk20a_mc_new()`. Dependencies: `gt215_mc_intr`, `nv50_mc_init`, `gk104_mc_intrs`, `gk104_mc_reset`, `nv04_mc_device`. Risks/study notes: extremely thin wrapper; platform-specific differences are handled outside this file.
