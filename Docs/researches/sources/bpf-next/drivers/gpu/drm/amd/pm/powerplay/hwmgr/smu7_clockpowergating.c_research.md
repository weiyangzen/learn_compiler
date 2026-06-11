# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_clockpowergating.c

Source group: `group-001585-3a265e9f0a8a`
Grouped report: `Docs/researches/groups/group-001585-3a265e9f0a8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_clockpowergating.c`
- Purpose: SMU7 clock/power-gating control for multimedia blocks and selected graphics/system sub-blocks.
- Important symbols:
  - Media gating: `smu7_powergate_uvd()`, `smu7_powergate_vce()`, `smu7_disable_clock_power_gating()`, plus internal UVD/VCE DPM enable/disable and power up/down helpers.
  - Clock-gating dispatcher: `smu7_update_clock_gatings()` maps packed `msg_id` bitfields to SMU messages and clock-gating masks for GFX/BIF/MC/DRM/HDP/SDMA/ROM blocks.
  - `smu7_powergate_gfx()` controls per-CU graphics power gating.
- Dependencies: `smu7_hwmgr.h`, `smu7_common.h`, `smum_send_msg_*`, and AMD IP block power/clock-gating calls on `amdgpu_device`.
- Integration role: runtime control layer between powerplay policy and SMU firmware for power/clock state of UVD/VCE/GFX and misc system blocks.
- Risks:
  - The `msg_id` encoding contract is implicit and external; if producers encode group/block/state bits incorrectly, the function returns `-EINVAL` or toggles the wrong feature.
  - UVD/VCE gating combines SMU table updates, SMU messages, and DRM IP-gating calls; ordering matters for safe bring-up/shutdown.
- Study notes: this file is mostly message selection logic; trace the macros in the headers to understand what each packed state bit enables.
