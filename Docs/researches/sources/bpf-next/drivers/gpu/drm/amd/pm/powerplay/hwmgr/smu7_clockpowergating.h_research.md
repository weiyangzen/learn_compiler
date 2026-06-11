# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_clockpowergating.h

Source group: `group-001585-3a265e9f0a8a`
Grouped report: `Docs/researches/groups/group-001585-3a265e9f0a8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_clockpowergating.h`
- Purpose: public declarations for SMU7 clock/power-gating routines.
- Important symbols: `smu7_powergate_vce()`, `smu7_powergate_uvd()`, `smu7_powergate_acp()`, `smu7_disable_clock_power_gating()`, `smu7_update_clock_gatings()`, `smu7_powergate_gfx()`.
- Dependencies: `smu7_hwmgr.h`.
- Integration role: lets other SMU7 backend components invoke gating services without depending on implementation details.
- Risks/study notes: `smu7_powergate_acp()` is declared here but not visible in the provided implementation subset, so its definition must live elsewhere.
