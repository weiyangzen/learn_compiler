# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu14/smu_v14_0_2_ppt.c

Source group: `group-001607-e8b102b5facb`
Grouped report: `Docs/researches/groups/group-001607-e8b102b5facb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu14/smu_v14_0_2_ppt.c`
- Purpose: SMU 14.0.2 backend for AMDGPU power management. It installs a `pptable_funcs` vtable and implements firmware messaging, PPT/OverDrive handling, DPM table construction, sensors/metrics, BACO, reset, PCIe tuning, and SMU-backed I2C.
- Important symbols/config:
  - Static ASIC maps: `smu_v14_0_2_message_map`, `smu_v14_0_2_clk_map`, `smu_v14_0_2_feature_mask_map`, `smu_v14_0_2_table_map`, `smu_v14_0_2_pwr_src_map`, `smu_v14_0_2_workload_map`.
  - Entry point: `smu_v14_0_2_set_ppt_funcs()` fills `smu->ppt_funcs`, maps, driver IF version, and mailbox registers via `smu_v14_0_2_init_msg_ctl()`.
  - Table lifecycle: `smu_v14_0_2_setup_pptable()`, `smu_v14_0_2_tables_init()`, `smu_v14_0_2_init_smc_tables()`.
  - Runtime state: `smu_v14_0_2_set_default_dpm_table()`, `smu_v14_0_2_read_sensor()`, `smu_v14_0_2_get_gpu_metrics()`, `smu_v14_0_2_set_power_profile_mode()`.
  - OverDrive path: `smu_v14_0_2_get_od_setting_limits()`, `smu_v14_0_2_od_edit_dpm_table()`, `smu_v14_0_2_upload_overdrive_table()`.
- Dependencies:
  - Heavily layered on shared SMU14/common helpers such as `smu_v14_0_*`, `smu_cmn_*`, `smu_driver_table_*`, and AMDGPU core structures.
  - Consumes firmware ABI structs from `smu14_driver_if_v14_0.h`, `smu_v14_0_2_pptable.h`, `smu_v14_0_2_ppsmc.h`, plus MP1 register offsets/masks.
  - Integrates with RAS, sysfs sensor ABI, i2c core, IRQ/reset flows, and ATOM/VBIOS-derived boot values.
- Integration role:
  - This is the chip-specific policy/mechanics layer beneath generic SMU code: most exported behavior is wired through `smu_v14_0_2_ppt_funcs`.
  - It translates Linux-facing requests into PMFW messages/tables and normalizes firmware metrics into AMDGPU sensor and `gpu_metrics_v1_3` formats.
- Risks:
  - `smu_v14_0_2_is_mode1_reset_supported()` and `smu_v14_0_2_mode2_reset()` are marked `TODO`; mode1 support currently returns `true` unconditionally while mode2 reset is a stub.
  - `smu_v14_0_2_setup_pptable()` skips setup for SR-IOV VFs, so later consumers must tolerate missing PPT-derived state.
  - OverDrive commit/restore logic relies on partial struct comparison starting at `VoltageOffsetPerZoneBoundary`; intentional, but easy to misread when changing struct layout.
  - `smu_v14_0_2_i2c_xfer()` packs all bytes into a single SMU request; command-count limits and message-direction transitions are subtle ABI constraints.
- Study notes:
  - Read this as three layers: static maps, table/bootstrap setup, then runtime control paths.
  - The DPM and OverDrive code is mostly “policy over shared helpers”; the firmware ABI details live in the table/message structs and bitmaps.
  - Sensor and metrics handling show the unit conversions expected by the AMDGPU user/kernel ABI.
