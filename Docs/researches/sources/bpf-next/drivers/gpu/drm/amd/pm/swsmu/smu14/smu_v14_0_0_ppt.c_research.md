# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu14/smu_v14_0_0_ppt.c

Source group: `group-001606-751660e28589`
Grouped report: `Docs/researches/groups/group-001606-751660e28589_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu14/smu_v14_0_0_ppt.c`
- Purpose: SMU14.0.0/14.0.1/14.0.4/14.0.5 APU-specific policy layer on top of `smu_v14_0.c`. It defines firmware message IDs, feature/table maps, SMU metrics decoding, watermarks, DPM queries/printing, fine-grained GFX OD, performance profiles, ISP/VPE/UMSCH enablement, MALL power-gating init, and the `pptable_funcs` instance.
- Important symbols/config:
  - Message ABI and table bindings: `smu_v14_0_0_message_map`, `smu_v14_0_0_feature_mask_map`, `smu_v14_0_0_table_map`, `smu_v14_0_0_dpm_features`.
  - SMC table lifecycle: `smu_v14_0_0_init_smc_tables()`, `*_fini_smc_tables()`.
  - Metrics/sensors: `smu_v14_0_0_get_smu_metrics_data()`, `*_read_sensor()`, `*_get_gpu_metrics()`.
  - Version-specialized clock table handling: `smu_v14_0_1_get_dpm_freq_by_index()` vs `smu_v14_0_0_get_dpm_freq_by_index()`, similar split for level counts and ultimate frequency; wrapped by `smu_v14_0_common_*`.
  - Fine-grained GFX control and profile logic: `smu_v14_0_0_emit_clk_levels()`, `*_set_soft_freq_limited_range()`, `*_force_clk_levels()`, `smu_v14_0_common_set_performance_level()`, `smu_v14_0_common_set_fine_grain_gfx_freq_parameters()`.
- Dependencies/integration:
  - Reuses shared SMU14 helpers for boot values, VCN/JPEG, gfxoff, mode2 reset, generic OD edit, IMU power-up, and driver-table location.
  - Branches on `amdgpu_ip_version()` in many helpers to handle `DpmClocks_t` vs `DpmClocks_t_v14_0_1` layout differences and different UMD pstate defaults.
  - Initializes its own message controller in `smu_v14_0_0_init_msg_ctl()` instead of using a shared initializer.
- Risks:
  - Several “common” wrappers ignore callee return values and always return `0`; failures from version-specific helpers can be lost.
  - Metrics semantics are firmware-version dependent, e.g. `GfxActivity` scaling switches when `smu->smc_fw_version > 0x5d4600`.
  - Hardcoded UMD pstate defaults (`700/678/1800`, `938`) and special-case VCN1/DCLK1 availability make behavior highly IP-version specific.
  - The OD path is intentionally limited to min/max GFX SCLK; callers expecting broader OD capability must not reuse dGPU assumptions.
- Study notes:
  - This file shows the SMU14 backend split clearly: common code in `smu_v14_0.c`, ASIC/APU layout differences here.
  - Good anchors are `smu_v14_0_0_set_ppt_funcs()`, `smu_v14_0_0_init_msg_ctl()`, and the `smu_v14_0_common_*` wrappers that normalize per-IP differences.
