# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/tonga_smumgr.c

Source group: `group-001597-bc3fd4696467`
Grouped report: `Docs/researches/groups/group-001597-bc3fd4696467_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/tonga_smumgr.c`
- Purpose: full SMU7.2/Tonga backend for PowerPlay; it boots SMU firmware, reads firmware header offsets, builds `SMU72_Discrete_DpmTable` contents, uploads timing/voltage/fan/fuse tables, and exposes runtime update hooks through `tonga_smu_funcs`.
- Important symbols/config: `tonga_power_tune_data_set_array`, clock-stretcher lookup/DDT tables, `tonga_start_*`, `tonga_init_smc_table`, `tonga_process_firmware_header`, MC register helpers, and `tonga_update_dpm_settings`; many paths are gated by `platformCaps`, `hwmgr->not_vf`, `od_enabled`, and voltage-control modes.
- Dependencies/integration: tightly coupled to `smu7_*` helpers, AtomBIOS (`atomctrl_get_*`, `atomctrl_set_*`), CGS register access, `SMU72_*` firmware ABI structs, and `smu7_hwmgr`/`phm_ppt_v1_information` tables; integration is register- and SRAM-offset-driven rather than buffer-based.
- Risks/study notes: correctness depends on exact endian conversions and matching SMU ABI layouts; the code contains dense magic thresholds and manual bitfield packing. Visible bug risk: `tonga_populate_cac_tables()` uses `index` inside the VDDGFX branch before assigning it. Good reading path is startup -> firmware header -> `init_smc_table()` -> per-domain population -> runtime patch paths (`update_sclk_threshold`, `update_dpm_settings`).
