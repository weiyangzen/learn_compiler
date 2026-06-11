# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/yellow_carp_ppt.c

Source group: `group-001606-751660e28589`
Grouped report: `Docs/researches/groups/group-001606-751660e28589_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/yellow_carp_ppt.c`
- Purpose: SMU 13.x “Yellow Carp” APU backend. Compared with `smu_v13_0_7_ppt.c`, it is lighter: table init/fini, sensor extraction, watermarks, gfxoff, DPM queries, fine-grained gfx clock OD, performance-level presets, mode2 reset, and a backend vtable.
- Important symbols/config:
  - Firmware interface maps: `yellow_carp_message_map`, `yellow_carp_feature_mask_map`, `yellow_carp_table_map`, `yellow_carp_dpm_features`.
  - Table lifecycle: `yellow_carp_init_smc_tables()`, `yellow_carp_fini_smc_tables()`.
  - Telemetry: `yellow_carp_get_smu_metrics_data()`, `yellow_carp_read_sensor()`, `yellow_carp_get_gpu_metrics()`.
  - Clock management: `yellow_carp_get_dpm_ultimate_freq()`, `yellow_carp_set_soft_freq_limited_range()`, `yellow_carp_emit_clk_levels()`, `yellow_carp_force_clk_levels()`, `yellow_carp_set_performance_level()`.
  - Fine-grained OD path is much narrower than dGPU OD: `yellow_carp_od_edit_dpm_table()` only manipulates GFX hard-min / soft-max.
- Dependencies/integration:
  - Uses generic SMU helpers for message sending, gfxoff control, VBIOS boot values, driver-table allocation, and feature-mask reads.
  - Directly reads `SMUIO_GFX_MISC_CNTL` MMIO for gfxoff status.
  - Encodes APU+dGPU SmartShift reporting via `yellow_carp_get_ss_power_percent()`, using raw metric fields rather than a generic helper.
- Risks:
  - The custom DPM/clock paths assume `clocks_table` has already been filled from firmware; many getters return derived values without additional null/validity checks beyond basic bounds.
  - `yellow_carp_get_dpm_profile_freq()` bakes in hardcoded UMD pstate defaults keyed by IP version, which is brittle if firmware behavior changes.
  - Sensor power/temperature scaling differs from the SMU 13.0.7 dGPU code; consumers must not assume identical semantics across backends.
- Study notes:
  - This backend is a good comparison point for how APU SMU support is structurally smaller and leans more on simple message-based clock control.
  - `yellow_carp_set_ppt_funcs()` shows the APU flag flip (`smu->is_apu = true`) and generic message-ctl initialization via `smu_v13_0_init_msg_ctl()`.
