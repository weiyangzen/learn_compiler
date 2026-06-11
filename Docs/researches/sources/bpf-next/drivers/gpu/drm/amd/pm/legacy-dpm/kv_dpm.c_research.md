# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/kv_dpm.c

Source group: `group-001582-726c86ad7e64`
Grouped report: `Docs/researches/groups/group-001582-726c86ad7e64_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/kv_dpm.c`
- Purpose: Kaveri/Kabini/Mullins legacy DPM implementation for AMDGPU. It builds SMU7 fusion DPM tables from AtomBIOS and runtime dependency tables, programs SMU/MMIO registers, manages per-block DPM/powergating, and exposes the backend through `amd_pm_funcs` and `amd_ip_funcs`.
- Important symbols/configuration: `kv_dpm_enable()` is the bring-up sequence; `kv_dpm_set_power_state()` is the main runtime transition path; `kv_parse_sys_info_table()` and `kv_parse_power_table()` consume AtomBIOS data; `kv_init_graphics_levels()`, `kv_upload_dpm_settings()`, `kv_populate_{uvd,vce,samu,acp}_table()` materialize SMU tables; `kv_enable_didt()`, `kv_enable_smc_cac()`, `kv_enable_ulv()`, `kv_enable_nb_dpm()` toggle platform features; `kv_dpm_powergate_{uvd,vce,samu,acp}()` coordinate block gating with SMU messages. Static tables like `didt_config_kv[]` encode register programming recipes.
- Dependencies: heavy use of `amdgpu_device`, DPM dynamic-state tables parsed elsewhere, AtomBIOS helpers (`amdgpu_atombios_get_clock_dividers`, `amdgpu_atom_parse_data_header`), SMU helpers from `kv_smc.c`, register access macros from `cikd.h`/SMU/GFX headers, and generic legacy helpers from `legacy_dpm.c`.
- Integration role: this is the ASIC-specific backend that `kv_dpm_early_init()` installs into `adev->powerplay.pp_funcs`; the generic legacy DPM layer later calls its hooks for state selection, thermal reactions, debugfs reporting, and sensor reads.
- Risks: lots of raw register/SMC SRAM writes with limited validation; multiple hardcoded thresholds and comments marked `???`; duplicated logic for Kabini/Mullins versus other KV-class parts increases divergence risk; BIOS-derived table counts are trusted heavily; big-endian SMU table fields require consistent `cpu_to_be*`/`be*_to_cpu` usage; many optional features are controlled by booleans and silently no-op if unset.
- Study notes: trace `kv_dpm_init() -> kv_dpm_enable() -> kv_dpm_set_power_state()` first. The key data flow is AtomBIOS/extended tables into `kv_power_info`, then into `SMU7_Fusion_DpmTable` fields in SMU SRAM, then runtime mask/force messages sent to the SMU.
