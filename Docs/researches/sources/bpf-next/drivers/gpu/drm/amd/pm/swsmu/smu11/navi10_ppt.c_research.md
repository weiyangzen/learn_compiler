# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c

Source group: `group-001602-fd73aa1e8370`
Grouped report: `Docs/researches/groups/group-001602-fd73aa1e8370_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`

Purpose: Navi10/Navi12/Navi14 SMU11 power-management backend for AMDGPU. It binds chip-specific SMU message IDs, feature masks, table layouts, metrics decoding, DPM/overdrive policy, BACO/runpm behavior, I2C-over-SMU, and sensor/sysfs-facing hooks into one `pptable_funcs` vtable.

Important symbols/configuration:
- Static mapping tables drive the ABI to PMFW: `navi10_message_map`, `navi10_clk_map`, `navi10_feature_mask_map`, `navi10_table_map`, `navi10_pwr_src_map`, `navi10_workload_map`, `navi1x_throttler_map`.
- Firmware/interface selection is keyed by MP1 IP version and SMC firmware cutoffs in `navi1x_get_smu_metrics_data`, `navi1x_get_gpu_metrics`, and `navi10_set_ppt_funcs`; constants `SMU11_DRIVER_IF_VERSION_NV10/NV12/NV14` are the driver/firmware contract points.
- PowerPlay ingestion path is `smu_v11_0_setup_pptable` -> `navi10_store_powerplay_table` -> `navi10_append_powerplay_table` -> `navi10_check_powerplay_table`; it merges VBIOS `smc_dpm_info` into `PPTable_t`, exposes `smu->od_settings`, and derives GPIO DC/BACO capability.
- DPM table bootstrap is `navi10_set_default_dpm_table`; each clock domain uses SMU queries when the corresponding feature bit is enabled, otherwise falls back to boot values. `SnapToDiscrete` controls fine-grained vs discrete interpretation.
- Metrics handling has legacy/current layout splits per ASIC+firmware revision. Current GFX average clock uses `SMU_11_0_GFX_BUSY_THRESHOLD` to choose pre/post deep-sleep fields.

Dependencies/integration role:
- Depends heavily on common SMU helpers (`smu_cmn_*`, `smu_v11_0_*`) plus AtomBIOS accessors and AMDGPU device flags (`pp_feature`, `pg_flags`, `in_runpm`, `in_suspend`).
- Exposes nearly all runtime PM functionality through `navi10_ppt_funcs`: feature gating, display notifications, power profiles, overdrive commit/restore, GPU metrics export, BACO enter/exit, and fan/power limits.
- Integrates firmware workarounds: secure-ASIC/UCLK restriction for early Navi10, UMC CDR workaround, DFLL PLL shutdown override for GFXOFF, and special BACO flow when audio function participates in runpm.

Risks:
- Many behaviors are version-gated by raw firmware numbers; wrong thresholds would silently decode the wrong metrics struct or apply the wrong workaround.
- Several helpers intentionally return `0` after internal failures in force/clock code paths (`navi10_force_clk_levels`), which can hide operational errors.
- Overdrive editing mixes raw user input with board limits and firmware table writes; mistakes here directly alter clocks/voltages and user profile persistence.
- I2C transport is firmware-mediated; command packing differs from later ASICs, so read/write semantics are fragile ABI surface.

Study notes:
- Read this as a “chip policy layer” over generic SMU11 code: tables/mappings define the ABI, while the vtable wires Linux PM operations to PMFW commands.
- The most reusable patterns are table setup, metrics-version switching, and sysfs/profile plumbing; the most Navi-specific areas are workarounds, peak/profiling clocks, and overdrive curve handling.
