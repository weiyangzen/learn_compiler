# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0_0_ppt.c

Source group: `group-001607-e8b102b5facb`
Grouped report: `Docs/researches/groups/group-001607-e8b102b5facb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0_0_ppt.c`
- Purpose: SMU15.0.0 APU-oriented backend. It defines the PMFW message/table/feature mapping, local metrics/DPM-table handling, watermark programming, manual OD for GFX, and the chip-specific `pptable_funcs`.
- Important symbols/config:
  - Static maps: `smu_v15_0_0_message_map`, `smu_v15_0_0_feature_mask_map`, `smu_v15_0_0_table_map`.
  - Table logic: `smu_v15_0_0_init_smc_tables()`, `smu_v15_0_0_update_table()`, `smu_v15_0_0_set_default_dpm_tables()`.
  - Metrics/sensors: `smu_v15_0_0_get_metrics_table()`, `smu_v15_0_0_get_smu_metrics_data()`, `smu_v15_0_0_read_sensor()`, `smu_v15_0_0_get_gpu_metrics()`.
  - DPM control: `smu_v15_0_0_emit_clk_levels()`, `smu_v15_0_0_force_clk_levels()`, `smu_v15_0_common_set_performance_level()`, `smu_v15_0_od_edit_dpm_table()`.
  - Entry point: `smu_v15_0_0_set_ppt_funcs()`.
- Dependencies:
  - Reuses many generic SMU15 helpers from `smu_v15_0.c`.
  - Depends on SMU15.0.0 PMFW ABI headers (`smu15_driver_if_v15_0_0.h`, `smu_v15_0_0_ppsmc.h`, `smu_v15_0_0_pmfw.h`).
- Integration role:
  - Supplies the chip-specific wiring for an APU PMFW that uses DRAM table transfers and a simpler metrics model than the datacenter-style 15.0.8 backend.
  - Sets `smu->is_apu = true`, which affects shared-layer firmware and power-message behavior.
- Risks:
  - Several “common” wrappers ignore return values from their inner helpers and always return `0` (`smu_v15_0_common_get_dpm_freq_by_index`, `smu_v15_0_common_get_dpm_ultimate_freq`, `smu_v15_0_common_get_dpm_level_count`, `smu_v15_0_common_set_fine_grain_gfx_freq_parameters`, `smu_v15_0_common_get_dpm_table`).
  - `smu_v15_0_0_get_smu_metrics_data()` hardcodes `METRICS_AVERAGE_DCLK` and voltage sensors to `0`, so ABI consumers get placeholders rather than true telemetry.
  - `smu_v15_0_0_clk_dpm_is_enabled()` maps both `UCLK` and `FCLK` to the same feature bit, which is intentional only if firmware couples them.
- Study notes:
  - The backend is compact because it leans on the shared SMU15 file for most generic behavior.
  - The message control block here uses a 3-argument mailbox, unlike SMU14 and SMU15.0.8.
