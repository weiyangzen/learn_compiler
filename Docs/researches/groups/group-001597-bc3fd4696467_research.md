## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/tonga_smumgr.c`
- Purpose: full SMU7.2/Tonga backend for PowerPlay; it boots SMU firmware, reads firmware header offsets, builds `SMU72_Discrete_DpmTable` contents, uploads timing/voltage/fan/fuse tables, and exposes runtime update hooks through `tonga_smu_funcs`.
- Important symbols/config: `tonga_power_tune_data_set_array`, clock-stretcher lookup/DDT tables, `tonga_start_*`, `tonga_init_smc_table`, `tonga_process_firmware_header`, MC register helpers, and `tonga_update_dpm_settings`; many paths are gated by `platformCaps`, `hwmgr->not_vf`, `od_enabled`, and voltage-control modes.
- Dependencies/integration: tightly coupled to `smu7_*` helpers, AtomBIOS (`atomctrl_get_*`, `atomctrl_set_*`), CGS register access, `SMU72_*` firmware ABI structs, and `smu7_hwmgr`/`phm_ppt_v1_information` tables; integration is register- and SRAM-offset-driven rather than buffer-based.
- Risks/study notes: correctness depends on exact endian conversions and matching SMU ABI layouts; the code contains dense magic thresholds and manual bitfield packing. Visible bug risk: `tonga_populate_cac_tables()` uses `index` inside the VDDGFX branch before assigning it. Good reading path is startup -> firmware header -> `init_smc_table()` -> per-domain population -> runtime patch paths (`update_sclk_threshold`, `update_dpm_settings`).

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/tonga_smumgr.h`
- Purpose: declares Tonga-specific backend state and helper data structures used by `tonga_smumgr.c`.
- Important symbols/config: `ASICID_IS_TONGA_P` revision check, `struct tonga_pt_defaults`, MC timing/register representations (`tonga_mc_reg_entry`, `tonga_mc_reg_table`), and `struct tonga_smumgr` holding SMU table images plus cached defaults.
- Dependencies/integration: includes `smu72_discrete.h`, `smu7_smumgr.h`, and `smu72.h`; `struct tonga_smumgr` is the concrete object stored in `hwmgr->smu_backend`.
- Risks/study notes: fixed-size arrays mirror firmware ABI sizes, so layout drift would be fatal; `validflag` is only 16 bits, so MC-register validity tracking is bitmask-limited. This header is mainly a map of what persistent state the C file mutates.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega10_smumgr.c`
- Purpose: SMU9/Vega10 manager built around SMU table transfers via VRAM buffers rather than direct SRAM table assembly.
- Important symbols/config: `vega10_copy_table_{from,to}_smc`, `vega10_enable_smc_features`, `vega10_verify_smc_interface`, `vega10_smu_init/fini/start_smu`, and `vega10_smu_funcs`; allocates tables for PPT, watermarks, AVFS, tools log, and AVFS fuse override.
- Dependencies/integration: uses `amdgpu_bo_create_kernel/free`, HDP flush/invalidate, `cgs_get_firmware_info`, SMU message helpers from `smu9_smumgr`, and SMU9 driver-interface types like `PPTable_t` and `Watermarks_t`.
- Risks/study notes: VF mode skips feature toggles and table uploads for security; `tools_size` is hardcoded to `0x19000`; many failures collapse to `-EINVAL`, hiding the original error. This file is useful as the first “table DMA to SMU” generation to compare against Vega12/Vega20.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega10_smumgr.h`
- Purpose: defines the minimal Vega10 SMU backend container and exported feature helpers.
- Important symbols/config: `MAX_SMU_TABLE`, `struct smu_table_entry` with explicit `table_id`, `struct smu_table_array`, and `struct vega10_smumgr`.
- Dependencies/integration: consumed by `vega10_smumgr.c`; `smu_table_entry` combines host-side BO handle, CPU pointer, GPU address, size, version, and SMU table selector.
- Risks/study notes: table-count and `table_id` mapping must stay aligned with firmware enums defined elsewhere; unlike later headers, this one bakes the SMU table id into each entry.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega12_smumgr.c`
- Purpose: Vega12 SMU9 manager following the same buffer-transfer model, extended for split 64-bit SMU feature masks and more table types.
- Important symbols/config: `vega12_copy_table_{from,to}_smc`, `vega12_enable_smc_features`, `vega12_get_enabled_smc_features`, `vega12_smu_init/fini/start_smu`, and `vega12_smu_funcs`; allocates PPT, watermarks, PM status log, AVFS fuse override, OverDrive, and metrics tables.
- Dependencies/integration: depends on `TABLE_COUNT`/table enums from `vega12/smu9_driver_if.h`, `smu9_smumgr` message helpers, `amdgpu_bo_*`, and HDP cache management.
- Risks/study notes: every transfer assumes the target table slot was initialized with nonzero `version`/`size`; error returns are normalized to `-EINVAL`; `tools_size` remains hardcoded. The visible evolution from Vega10 is mostly in feature-mask handling and supported table inventory.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega12_smumgr.h`
- Purpose: declares Vega12 SMU table storage and 64-bit feature-mask helpers.
- Important symbols/config: `struct smu_table_entry`, `struct smu_table_array entry[TABLE_COUNT]`, `SMU_FEATURES_{LOW,HIGH}_{MASK,SHIFT}`, and exported `vega12_*smc_features` APIs.
- Dependencies/integration: includes `hwmgr.h`, `vega12/smu9_driver_if.h`, and `vega12_hwmgr.h`; unlike Vega10, the per-entry struct omits `table_id`, so callers pass enum values directly.
- Risks/study notes: low/high mask macros are part of the ABI contract for message splitting; header structure strongly suggests Vega12 table ids are identical to entry indices.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega20_smumgr.c`
- Purpose: Vega20/SMU11 manager with its own MP1 message transport, table transfer helpers, feature toggles, and activity-monitor coefficient table support.
- Important symbols/config: MP aperture/address constants, `vega20_wait_for_response`, `vega20_send_msg_to_smc{,_with_parameter}`, `vega20_copy_table_{from,to}_smc`, `vega20_set/get_activity_monitor_coeff`, `vega20_set_pptable_driver_address`, and `vega20_smu_funcs`.
- Dependencies/integration: uses SOC15/MP1 MMIO macros, `smu11_driver_if.h` table types, `amdgpu_bo_*`, HDP cache ops, `smu_v11_0_i2c_control_{init,fini}`, and `smu7_convert_fw_type_to_cgs` for firmware lookup.
- Risks/study notes: direct register protocol is sensitive to exact response semantics; hardcoded SMN/aperture constants are ABI-critical. Visible cleanup bug risk: if `smu_v11_0_i2c_control_init()` fails, the just-allocated `TABLE_ACTIVITY_MONITOR_COEFF` buffer is not freed on the `err4` path. This file is the clearest example of PowerPlay transitioning from shared SMU helpers to per-generation transport logic.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega20_smumgr.h`
- Purpose: declares Vega20 SMU11 backend state plus exported helpers for features, activity-monitor coefficients, PPT address setup, and SMC-running detection.
- Important symbols/config: `struct smu_table_entry`, `entry[TABLE_COUNT]`, `SMU_FEATURES_{LOW,HIGH}_{MASK,SHIFT}`, and API declarations such as `vega20_set_activity_monitor_coeff()`.
- Dependencies/integration: couples `hwmgr.h` with `smu11_driver_if.h`; this header is the shared contract for the Vega20 SMU table manager.
- Risks/study notes: table indexing must stay consistent with `TABLE_COUNT` enums; the header reveals the Vega20 backend keeps no extra policy state beyond allocated SMU tables.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vegam_smumgr.c`
- Purpose: large SMU75/Vega M PowerPlay backend similar to Tonga, but with AI-style clock-divider programming, AVFS population, BIF-SCLK handling, and SMU75-specific DPM table layout.
- Important symbols/config: `vegam_power_tune_data_set_array`, `Range_Table`, startup paths, `vegam_get_sclk_range_table`, `vegam_calculate_sclk_params`, AVFS/clock-stretcher helpers, `vegam_init_smc_table`, and `vegam_smu_funcs`.
- Dependencies/integration: relies on SMU7-era helpers (`smu7_*`), AtomBIOS divider/fuse/AVFS APIs, CGS register access, `SMU75_*` ABI structs, and PowerPlay tables under `smu7_hwmgr`/`phm_ppt_v1_information`.
- Risks/study notes: very heavy use of packed voltages, magic tuning constants, and endianness conversion. `vegam_get_dependency_volt_by_clk()` treats `SMU_VoltageLevel` as a packed integer bitfield, so structure/ABI assumptions are stricter than in Tonga. `vegam_thermal_setup_fan_table()` intentionally disables microcode fan control rather than programming a table. Study it as “Tonga pattern + AVFS + different PLL programming model.”

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/vegam_smumgr.h`
- Purpose: defines Vega M backend state, tuning constants, and power-tune/range-table metadata used by `vegam_smumgr.c`.
- Important symbols/config: `SMC_RAM_END`, DPM tuning shift constants and packed defaults, `struct vegam_pt_defaults`, `struct vegam_range_table`, and `struct vegam_smumgr`.
- Dependencies/integration: includes `smu75_discrete.h` and `smu7_smumgr.h`; `vegam_smumgr` stores the full SMU75 DPM image, AVFS-related range cache, and BIF-SCLK table.
- Risks/study notes: the packed tuning constants (`GraphicsDPMTuning_VEGAM`, `SclkDPMTuning_VEGAM`, etc.) are opaque but operationally important; changing them without decoding their field layout would be risky.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/Makefile`
- Purpose: top-level build glue for the newer `swsmu` subtree, not legacy `smumgr`; it pulls sub-Makefiles for `smu11` through `smu15` and adds common manager objects.
- Important symbols/config: `AMD_SWSMU_PATH`, `SWSMU_LIBS = smu11 smu12 smu13 smu14 smu15`, included per-generation Makefiles, and `SWSMU_MGR = amdgpu_smu.o smu_cmn.o`.
- Dependencies/integration: depends on outer variables like `FULL_AMD_PATH` and appends into `AMD_POWERPLAY_FILES`; this is build-time integration rather than runtime code.
- Risks/study notes: the generation list is manual, so adding/removing an SMU family requires Makefile edits in two places; useful for understanding where newer SMU support diverges from the older `powerplay/smumgr` path.
