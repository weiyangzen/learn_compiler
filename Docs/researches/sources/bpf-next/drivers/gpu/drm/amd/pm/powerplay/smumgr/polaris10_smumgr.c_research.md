# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/polaris10_smumgr.c

Source group: `group-001596-6f14eadbdbc9`
Grouped report: `Docs/researches/groups/group-001596-6f14eadbdbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/polaris10_smumgr.c`
Purpose: Polaris10-family SMU manager implementation for SMU7-era discrete GPUs. It boots SMU firmware, discovers firmware table offsets, builds and uploads the SMU74 DPM table, pushes power/thermal/AVFS policy, and exposes the `pp_smumgr_func` vtable used by higher powerplay code.

Important symbols/configuration: large static defaults drive behavior: `polaris10_power_tune_data_set_array`, `Range_Table`, AVFS graphics/memory bootstrap levels, `POLARIS10_SMC_SIZE`, `VDDC_VDDCI_DELTA`, `SMC_RAM_END`. Core entrypoints are `polaris10_start_smu`, `polaris10_init_smc_table`, `polaris10_process_firmware_header`, `polaris10_update_dpm_settings`, and the exported `polaris10_smu_funcs`. The file heavily populates `SMU74_Discrete_DpmTable`, `SMU74_Discrete_PmFuses`, and related SMU74 ABI structs.

Dependencies: built on `smu7_smumgr` helpers for SRAM IO, firmware upload, message passing, and power-virus setup; on atom BIOS helpers (`atomctrl_*`) for dividers, timings, efuses, GPIO assignments, AVFS, and MC tables; on `pp_hwmgr`/`smu7_hwmgr`/PPTable structures for runtime policy; and on raw register access macros (`cgs_*`, `PHM_*`, `WREG`-style indirect fields).

Integration role: this is the ASIC-specific layer between generic powerplay (`smumgr.c`) and the Polaris SMU firmware ABI. It translates PPTable and runtime DPM state into firmware-resident tables, including graphics/memory/link/ACPI/UVD/VCE/SAMU levels, thermal/fan policy, VR routing, clock stretching, AVFS, and PM fuse programming.

Risks: `polaris10_get_dependency_volt_by_clk()` has visible edge-case hazards in the “clock above max table entry” path: one branch writes VDDCI using `VDDC_SHIFT`, and another uses `dep_table->entries[i]` after `i == count`, which looks out-of-bounds. Many SMU message wrappers ignore returned failure codes beyond logging. Several code paths depend on precise host/SMC endian conversions and packed-offset writes into SMU SRAM; mistakes here are firmware ABI breakage, not normal C bugs. `atomctrl_get_pp_assign_pin()` success handling appears inconsistent with other atomctrl call sites in this subset, worth verifying before trusting GPIO setup behavior.

Study notes: follow the control flow in this order: `polaris10_smu_init` -> `polaris10_start_smu` -> `polaris10_process_firmware_header` -> `polaris10_init_smc_table`. The table-population helpers are grouped by domain and mostly write directly into `smu_data->smc_state_table` before one bulk upload. AVFS support is layered: hardware presence check, per-boot table population, then runtime enable via `polaris10_thermal_avfs_enable`.
