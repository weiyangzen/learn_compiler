# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v12_1.h

Source group: `group-001346-5d70fa049aae`
Grouped report: `Docs/researches/groups/group-001346-5d70fa049aae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v12_1.h`
- Purpose: declares gfx12.1-specific GMC helper entry points.
- Important symbols: `gmc_v12_1_set_gmc_funcs`, `gmc_v12_1_set_irq_funcs`, `gmc_v12_1_init_vram_info`.
- Dependencies/integration: called from generic `gmc_v12_0.c` during early/sw init.
- Risks/study notes: unlike earlier headers, this exports helper procedures rather than a top-level IP block, highlighting that v12.1 is an extension of v12.0 GMC.
