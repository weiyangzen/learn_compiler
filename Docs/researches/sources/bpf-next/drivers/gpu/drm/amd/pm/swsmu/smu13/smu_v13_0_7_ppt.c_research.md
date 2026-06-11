# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c

Source group: `group-001606-751660e28589`
Grouped report: `Docs/researches/groups/group-001606-751660e28589_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`
- Purpose: SMU 13.0.7 power-management backend for an AMDGPU dGPU ASIC. It binds firmware message IDs, feature/table/clock mappings, allocates SMU-side tables, exposes telemetry/sensors/sysfs clock views, manages OverDrive state, power limits, PCIe tuning, thermal ranges, BACO/mode1 reset, and populates the `pptable_funcs` vtable consumed by the generic SMU layer.
- Important symbols/config:
  - Static maps: `smu_v13_0_7_message_map`, `smu_v13_0_7_clk_map`, `smu_v13_0_7_feature_mask_map`, `smu_v13_0_7_table_map`, `smu_v13_0_7_pwr_src_map`, `smu_v13_0_7_workload_map`, `smu_v13_0_7_throttler_map`.
  - Table/bootstrap flow: `smu_v13_0_7_setup_pptable()`, `*_get_pptable_from_pmfw()`, `*_store_powerplay_table()`, `*_append_powerplay_table()`, `*_check_powerplay_table()`.
  - DPM/telemetry: `smu_v13_0_7_set_default_dpm_table()`, `*_get_smu_metrics_data()`, `*_read_sensor()`, `*_emit_clk_levels()`, `*_force_clk_levels()`, `*_get_gpu_metrics()`.
  - OverDrive: `smu_v13_0_7_is_od_feature_supported()`, `*_get_od_setting_limits()`, `*_od_edit_dpm_table()`, `*_set_default_od_settings()`, `*_restore_user_od_settings()`.
  - Reset/firmware control: `smu_v13_0_7_check_fw_status()`, `*_mode1_reset()`, `*_init_msg_ctl()`, `smu_v13_0_7_set_ppt_funcs()`.
- Dependencies/integration:
  - Heavily depends on generic SMU helpers in `smu_v13_0.*` and `smu_cmn.*` for SMC messaging, table DMA/update, feature-mask manipulation, DPM table printing, and common performance-level control.
  - Reads VBIOS/ATOM tables through `amdgpu_atombios_get_data_table()` and `get_index_into_master_table()`.
  - Touches PCIe/MP1 MMIO registers directly for firmware status and debug mailbox setup; uses `amdgpu_ras_intr_triggered()` to suppress sysfs reads during RAS events.
- Risks:
  - OverDrive state handling is subtle: `FeatureCtrlMask` is treated as per-operation command metadata, while persistent user settings are tracked by partial `memcmp`/`memcpy` from `VoltageOffsetPerZoneBoundary` onward; layout changes would be fragile.
  - Multiple unit conventions are mixed: boot clocks are divided by 100, temperatures are scaled by `SMU_TEMPERATURE_UNITS_PER_CENTIGRADES`, power sometimes left-shifted by 8; mistakes here would surface as user-visible telemetry bugs.
  - Some paths assume firmware/table fields exist and are coherent, e.g. fan curve limits, PPT overdrive percentages, `GameClockAc` clipping, and combo-pptable availability under SCPM.
  - `smu_v13_0_7_mode1_reset()` disables HW access and sleeps after a debug SMC message; this is safety-critical and MMIO ordering depends on the `smp_mb()`.
- Study notes:
  - This file is the ASIC-specific policy layer above `smu_v13_0.c`: most functions either translate generic requests into firmware-specific messages/tables or post-process returned firmware data.
  - The best entry points for tracing behavior are `smu_v13_0_7_set_ppt_funcs()`, `smu_v13_0_7_setup_pptable()`, `smu_v13_0_7_set_default_dpm_table()`, and `smu_v13_0_7_od_edit_dpm_table()`.
  - The sysfs-facing clock/OD text is built in `smu_v13_0_7_emit_clk_levels()`, which is a useful reference for what userspace can tune/read.
