# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/hdp_v4_0.c

Source group: `group-001347-bb199053667e`
Grouped report: `Docs/researches/groups/group-001347-bb199053667e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/hdp_v4_0.c`
- Purpose/integration: HDP v4 implementation for cache invalidation, register init, clock-gating/light-sleep toggles, and HDP RAS error counting. GMC v9 explicitly wires `hdp_v4_0_ras` into its early init.
- Important symbols/config: `hdp_v4_0_invalidate_hdp`; `hdp_v4_0_update_clock_gating`; `hdp_v4_0_init_registers`; `hdp_v4_0_ras_hw_ops`; special-case register alias `mmHDP_MEM_POWER_CTRL` for Vega20 naming differences; version-specific behavior for HDP IP 4.0.x, 4.1.x, 4.4.x.
- Dependencies: uses SOC15 MMIO helpers, RAS support checks, and generic HDP flush via `amdgpu_hdp_generic_flush`.
- Risks/study notes: invalidation is disabled entirely for HDP IP `4.4.0/4.4.2/4.4.5`; clock-gating implementation changes register families by IP version; VF mode skips register programming in init. Study together with GMC init because HDP base programming depends on `adev->gmc.vram_start`.
