# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/hdp_v6_0.c

Source group: `group-001347-bb199053667e`
Grouped report: `Docs/researches/groups/group-001347-bb199053667e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/hdp_v6_0.c`
- Purpose/integration: HDP v6 clock/power gating implementation; unlike v5.x it exposes only flush via `amdgpu_hdp_generic_flush` and gating-state helpers.
- Important symbols/config: `hdp_v6_0_update_clock_gating`; `hdp_v6_0_get_clockgating_state`; special-case register alias `regHDP_CLK_CNTL_V6_1` for HDP IP 6.1.0.
- Dependencies: SOC15 register helpers and HDP v6 register headers.
- Risks/study notes: no custom invalidate or init hook is present. Version `6.1.0` uses a different clock-control register offset, so register tracing must branch on `amdgpu_ip_version`.
