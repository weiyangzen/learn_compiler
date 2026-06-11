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

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.h`

Purpose: small header for Navi10-family tuning constants and the setup entry point.

Important symbols/configuration:
- Defines peak and profiling clocks used by `navi10_populate_umd_state_clk`: `NAVI10_PEAK_SCLK_*`, `NAVI10_UMD_PSTATE_PROFILING_*`, `NAVI14_*`, `NAVI12_UMD_PSTATE_PEAK_GFXCLK`.
- `NAVI10_VOLTAGE_SCALE` is the voltage-unit conversion factor used when printing/storing OD VDDC curve values.
- Exports `navi10_set_ppt_funcs(struct smu_context *smu)`; this is the only visible integration hook.

Dependencies/integration role:
- Included by `navi10_ppt.c`; constants there feed UMD pstate policy and OD voltage formatting.
- No structs or inline helpers here, so ABI impact is mostly numeric policy values.

Risks:
- These are hard-coded SKU/family values; if stale or mismatched to firmware expectations, UMD “standard/peak” states or OD display conversions become inaccurate.
- The header does not document units beyond naming; readers must infer MHz and scaled millivolts from use sites.

Study notes:
- Treat this as policy data, not framework code.
- Cross-reference every constant with `navi10_populate_umd_state_clk` and OD code to understand where userspace-visible frequencies originate.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`

Purpose: SMU11.0.7+ backend for Sienna Cichlid and close derivatives (Navy Flounder, Dimgrey Cavefish, Beige Goby). It extends the Navi10 pattern with newer firmware tables, multi-generation metrics formats, ECC/STB support, GPO control, SmartShift reporting, mode1/mode2 reset support, and Beige Goby PPTable layout differences.

Important symbols/configuration:
- `GET_PPTABLE_MEMBER` abstracts two PPTable layouts (`PPTable_t` vs `PPTable_beige_goby_t`) and is central to most field access.
- Mapping tables mirror the Navi10 design but add newer concepts: `FEATURE_DPM_FCLK`, `FEATURE_DPM_GFX_GPO`, `FEATURE_MM_DPM_PG`, `TAB_MAP(ECCINFO)`, extra VCLK/DCLK lanes, and reset/GPO/USB messages in `sienna_cichlid_message_map`.
- `get_table_size()` and `sienna_cichlid_setup_pptable()` control PPTable storage/import, including a later OEM quirk patch (`sienna_cichlid_patch_pptable_quirk`) that rewrites `BoardReserved` / `FreqTableGfx` for specific ASUS boards.
- Metrics logic is more complex than Navi10: `sienna_cichlid_get_smu_metrics_data` and `sienna_cichlid_get_gpu_metrics` switch among base/V2/V3 external metrics by IP version and SMC firmware thresholds, and also derive SmartShift percentages and unique IDs.
- Added subsystems include ECC table export (`sienna_cichlid_get_ecc_info`), STB FIFO setup/collection (`sienna_cichlid_stb_init`, `sienna_cichlid_stb_get_data_direct`), GPO control (`sienna_cichlid_gpo_control`), and PMFW mode2 reset (`sienna_cichlid_mode2_reset`).

Dependencies/integration role:
- Shares the same common SMU11 helper stack as Navi10, but also depends on `amdgpu_ras.h`, external metrics/ECC structures from `smu_v11_0_7_*`, and PCI/PSP state for reset handling.
- The `sienna_cichlid_ppt_funcs` table is the runtime integration contract. Compared with Navi10 it adds `mode1_reset_is_support`, `mode1_reset`, `gpo_control`, `stb_collect_info`, `get_ecc_info`, `get_unique_id`, and `mode2_reset`.
- It adapts multi-instance VCN/JPEG power gating and clocks, uses MM_DPM_PG instead of separate VCN/JPEG feature bits, and exposes different FRU/RAS EEPROM bus assignments.

Risks:
- The Beige Goby dual-layout abstraction is pointer-arithmetic based; any struct drift would corrupt field interpretation across many helpers.
- Firmware-version branching is pervasive; wrong thresholds could misread external metrics, disable features, or expose bogus telemetry.
- OEM quirk patching mutates imported PPTable data in-driver, which is powerful but easy to regress for board-specific behavior.
- Reset, STB, and ECC paths are privileged firmware/hardware interfaces; failures here affect reliability, observability, and recovery rather than only telemetry.

Study notes:
- This file is best read as “Navi10 plus second-generation SMU11 capabilities.”
- Focus first on `GET_PPTABLE_MEMBER`, metrics version selection, and the expanded `pptable_funcs`; those explain most of the structural differences from Navi10.
- The VCN/DCLK/VCLK multi-instance handling and external metrics container are the biggest mechanical changes versus older ASIC support.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.h`

Purpose: header for Sienna Cichlid-family constants and the setup entry point.

Important symbols/configuration:
- `POWER_SOURCE_e` defines local AC/DC enumeration values.
- Profiling clock constants feed `sienna_cichlid_populate_umd_state_clk`: `SIENNA_CICHLID_UMD_PSTATE_PROFILING_*`, `DIMGREY_CAVEFISH_UMD_PSTATE_PROFILING_*`, `BEIGE_GOBY_UMD_PSTATE_PROFILING_*`.
- Exports `sienna_cichlid_set_ppt_funcs(struct smu_context *smu)`.

Dependencies/integration role:
- Consumed by `sienna_cichlid_ppt.c` for userspace-visible “standard” pstate selection across ASIC variants.
- This header is lightweight; most chip behavior lives in the `.c` file and shared SMU headers.

Risks:
- Constants are baked policy and variant-specific; incorrect values skew profiling/UMD state expectations without compile-time detection.
- `POWER_SOURCE_e` appears local to this header subset; its broader use is not visible here.

Study notes:
- Use this header mainly as a lookup table for pstate policy values referenced from `sienna_cichlid_populate_umd_state_clk`.
- The real architectural entry point is the single exported function that installs the Sienna-family vtable and maps.
