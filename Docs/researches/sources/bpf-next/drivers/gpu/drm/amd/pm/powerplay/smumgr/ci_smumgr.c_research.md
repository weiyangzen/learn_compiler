# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/ci_smumgr.c

Source group: `group-001594-04e97ddb1075`
Grouped report: `Docs/researches/groups/group-001594-04e97ddb1075_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/ci_smumgr.c`
Purpose: ASIC-specific SMU manager implementation for CI/Hawaii/Bonaire/Saturn-class SMU7 hardware. It uploads SMU firmware, discovers firmware header offsets, constructs and uploads the SMU DPM table, memory-controller tables, PM fuses, and fan tables, and exposes the `pp_smumgr_func` vtable.

Important symbols/configuration:
- SRAM access helpers: `ci_set_smc_sram_address`, `ci_copy_bytes_to_smc`, `ci_read_smc_sram_dword`.
- Firmware bring-up: `ci_load_smc_ucode`, `ci_upload_firmware`, `ci_process_firmware_header`, `ci_start_smc`, `ci_stop_smc`.
- DPM table population pipeline: `ci_init_smc_table` orchestrates graphics/memory/link/ACPI/UVD/VCE/ACP/boot/BAPM/VR/ULV setup and uploads nearly the entire `SMU7_Discrete_DpmTable`.
- Clock parameter generation: `ci_calculate_sclk_params`, `ci_calculate_mclk_params`, plus helpers for phase shedding, deep sleep divider, strobe/EDC thresholds, and dependency-table voltage lookup.
- Memory-controller programming: MC register table conversion/upload and DRAM timing table generation (`ci_initialize_mc_reg_table`, `ci_program_memory_timing_parameters`, `ci_update_and_upload_mc_reg_table`).
- Runtime adjustment: `ci_update_dpm_settings`, `ci_update_uvd_smc_table`, `ci_update_vce_smc_table`, `ci_update_sclk_threshold`.
- Static per-device defaults are encoded in `defaults_*` tables and selected by PCI device ID.

Dependencies:
- Heavy dependence on broader AMDGPU PowerPlay infrastructure: `pp_hwmgr`, `smu7_hwmgr`, AtomBIOS helpers (`atomctrl_*`), register access macros (`PHM_*`, `cgs_*`), firmware metadata (`cgs_get_firmware_info`), and SMU7 table/layout types from headers not shown here.
- Uses many hardware register definition headers for SMU, DCE, BIF, GFX, GMC blocks.

Integration role:
- This file is the concrete SMU backend behind the generic declarations in `smumgr.h`.
- The final `ci_smu_funcs` structure wires CI-specific implementations into higher-level PowerPlay control flow.

Risks:
- Binary-layout sensitivity is high: many writes use `offsetof(...)` into firmware-owned tables and raw SMC SRAM addresses.
- Endianness conversions are pervasive and uneven; missing one field would create silent firmware misconfiguration.
- Some helpers log errors but still return `0` (`ci_send_msg_to_smc`), which weakens error propagation.
- Thresholds and device-ID quirks are hardcoded, including revision-specific memory-level patches and magic values like `0x40035`, `40000`, and `SMC_RAM_END 0x40000`.
- Several paths assume dependency tables exist and counts align; assertions guard some, but not all, combinations.

Study notes:
- The core flow is: upload firmware -> read firmware header offsets -> build `smc_state_table` in host memory -> upload to SMC SRAM -> optionally push PM fuses, fan table, MC timing/register tables -> start SMC.
- For understanding runtime behavior, focus on `ci_init_smc_table`, `ci_populate_all_graphic_levels`, `ci_populate_all_memory_levels`, and `ci_update_dpm_settings`.
- For suspend/resume or firmware issues, inspect SRAM access helpers and header-offset discovery first.
