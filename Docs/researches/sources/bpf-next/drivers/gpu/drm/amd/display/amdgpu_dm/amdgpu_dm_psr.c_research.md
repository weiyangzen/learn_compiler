# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_psr.c

Source group: `group-001376-c76fb78bfbc9`
Grouped report: `Docs/researches/groups/group-001376-c76fb78bfbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_psr.c`
- Purpose: eDP Panel Self Refresh capability detection, setup, enable/disable, and wait-for-exit helpers.
- Important symbols/config: `link_supports_psrsu()` checks DMUB, DCN version, DPCD ALPM/PSR-SU caps, and debug mask; `amdgpu_dm_set_psr_caps()` chooses `DC_PSR_VERSION_1` vs `DC_PSR_VERSION_SU_1`; `amdgpu_dm_psr_enable()` programs static-screen triggers and power optimizations.
- Dependencies/integration: Consumes DPCD/link capability fields, DC PSR setup/state APIs, and power helper calculations (`mod_power_calc_psr_configs()`).
- Risks/study notes: PSR-SU is explicitly disabled at the end of capability probing despite earlier checks, so current behavior is intentionally conservative; eDP panel instance 1 is hard-disabled; wait loop in `amdgpu_dm_psr_wait_disable()` busy-waits up to ~500 ms.
