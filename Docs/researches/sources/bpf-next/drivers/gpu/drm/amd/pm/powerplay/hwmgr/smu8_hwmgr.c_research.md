# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu8_hwmgr.c

Source group: `group-001587-d09dd505d329`
Grouped report: `Docs/researches/groups/group-001587-d09dd505d329_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu8_hwmgr.c`
- Purpose: full SMU8 hardware-manager backend for Carrizo/Stoney-class APUs, including boot-state construction, PPT patch/upload, DPM limit management, NB DPM policy, media power gating, sensor reads, and the exported `pp_hwmgr_func` vtable.
- Important symbols/config: `smu8_magic` guards casts to `struct smu8_power_state`; `smu8_get_*_level()` map requested clocks to table indices based on soft/hard min/max messages; `smu8_initialize_dpm_defaults()` seeds many policy knobs and platform caps.
- Key logic: `smu8_get_system_info_data()` parses Atom `IntegratedSystemInfo` rev 1.9 into `smu8_sys_info`; `smu8_upload_pptable_to_smu()` patches the SMU clock table from runtime dependency tables and PLL-divider queries; `smu8_update_sclk_limit()` and friends push updated limits to the SMC; `smu8_apply_state_adjust_rules()` decides NB P-state forcing from display/memory pressure; media/ACP power-gating paths coordinate IP block gating with SMC feature toggles.
- Dependencies/integration: deeply tied to Atom tables, `smum_send_msg_to_smc*`, powerplay dependency tables in `hwmgr->dyn_state`, `amdgpu_device_ip_set_*gating_state()`, and sysfs-facing helpers like `emit_clock_levels`.
- Risks/study notes: many helper calls ignore SMC return codes; `smu8_get_clock_by_type()` trusts `smu8_get_max_sclk_level()` when indexing tables, so table-count mismatches would be hazardous; `smu8_init_dynamic_state_adjustment_rule_settings()` ignores its `disp_voltage_table` argument; this file is the central control-flow hub for SMU8.
