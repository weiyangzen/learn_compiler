# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/hdp_v5_0.c

Source group: `group-001347-bb199053667e`
Grouped report: `Docs/researches/groups/group-001347-bb199053667e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/hdp_v5_0.c`
- Purpose/integration: HDP v5 ops with explicit invalidate, medium-grain clock gating, SRAM power-mode control, and basic register init.
- Important symbols/config: `hdp_v5_0_update_mem_power_gating` sequences clock override before changing LS/DS/SD modes; `hdp_v5_0_update_medium_grain_clock_gating` toggles multiple soft-override bits; `hdp_v5_0_funcs` exports invalidate/init/gating hooks.
- Dependencies: SOC15 HDP v5 register headers and `amdgpu_ring_emit_wreg` for optional ring-based invalidate.
- Risks/study notes: only one LS/DS/SD mode is enabled at once; RC shutdown falls back to DS/LS when IPH uses SD. Ordering is critical: force clocks on, clear all gating, program desired mode, then release overrides.
