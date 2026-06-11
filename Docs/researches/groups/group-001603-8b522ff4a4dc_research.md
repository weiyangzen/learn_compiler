## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/smu_v11_0.c`
- Purpose: common SMU11 support layer for AMDGPU power management. It handles SMU firmware load/check, powerplay table setup, table allocation/teardown, boot clock discovery from ATOM BIOS, SMC message plumbing, interrupt handling, BACO/reset flows, DPM range control, fan control, PCIe link queries, and feature toggles used by ASIC-specific `ppt_funcs`.
- Important symbols: `smu_v11_0_init_microcode`, `smu_v11_0_load_microcode`, `smu_v11_0_setup_pptable`, `smu_v11_0_init_smc_tables`, `smu_v11_0_get_vbios_bootup_values`, `smu_v11_0_set_soft_freq_limited_range`, `smu_v11_0_set_hard_freq_limited_range`, `smu_v11_0_set_performance_level`, `smu_v11_0_baco_set_state`, `smu_v11_0_irq_process`, `smu_v11_0_init_msg_ctl`. Firmware blobs are declared with `MODULE_FIRMWARE(...)`.
- Configuration and hardware coupling: hardcoded register offsets and masks for THM/MP/SMUIO/PCIe; many `amdgpu_ip_version()` branches gate behavior for specific chips; BACO, GFXOFF, fan, display count, and power-limit code all depend on feature bits and firmware message availability.
- Dependencies: core AMDGPU/SMU headers (`amdgpu.h`, `amdgpu_smu.h`, `smu_cmn.h`), ATOM BIOS helpers, SOC15 register macros, firmware header structs, IRQ framework, reboot/poweroff helpers.
- Integration role: provides reusable backend operations that ASIC-specific files like Vangogh or later SMU families can reuse via `ppt_funcs`; it is the bridge between generic SMU abstractions and low-level register/SMC transactions.
- Risks: many paths trust firmware/table layout versions and message support; unit conversions vary (`10 KHz`, `MHz`, PWM scale, milliwatts/watts); some functions ignore return values from ATOM clock queries; state is spread across `smu_table`, `smu_dpm`, `smu_power`, and `user_dpm_profile`, so partial init/failure paths matter.
- Study notes: good entry points are `smu_v11_0_get_vbios_bootup_values` for BIOS-derived state, `smu_v11_0_set_performance_level` for policy-to-clock mapping, and `smu_v11_0_irq_process` for runtime events. The file effectively defines the SMU11 contract consumed by per-ASIC policy modules.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.c`
- Purpose: Vangogh-specific SMU11/APU policy layer. It binds Vangogh message/feature/table/workload mappings to the common SMU framework and implements APU-specific clock, metrics, power-profile, power-limit, watermark, GFXOFF, and overdrive behavior.
- Important symbols: static maps `vangogh_message_map`, `vangogh_feature_mask_map`, `vangogh_table_map`, `vangogh_workload_map`, `vangogh_throttler_map`; init/helpers like `vangogh_tables_init`, `vangogh_init_smc_tables`, `vangogh_is_dpm_running`; user-facing control paths such as `vangogh_common_emit_clk_levels`, `vangogh_set_performance_level`, `vangogh_od_edit_dpm_table`, `vangogh_read_sensor`, `vangogh_common_get_gpu_metrics`; registration via `vangogh_set_ppt_funcs`.
- Configuration and ABI details: multiple GPU metrics layouts are supported (`gpu_metrics_v2_2`, `v2_3`, `v2_4`) and selected by `smc_fw_version`/`smc_fw_if_version`; legacy vs new `SmuMetrics` structs are both handled; GFXOFF uses SMUIO register fields and SMU messages like `GetGfxOffStatus`, `LogGfxOffResidency`.
- Dependencies: relies on `smu_v11_0` common helpers for table allocation, IRQs, message control, boot values, generic power context, and some controls (`gfx_off_control`, `notify_memory_pool_location`, `set_driver_table_location`); depends on Vangogh-specific firmware interface headers and register headers.
- Integration role: fills a `pptable_funcs` instance with Vangogh overrides and common SMU11 callbacks, then installs maps and marks `smu->is_apu = true`. This is the ASIC binding layer the generic SMU core will call through.
- Risks: behavior changes heavily with firmware version thresholds; several profile setters ignore return values from helper calls in some branches; CPU clock/temperature arrays assume a core count discovered at runtime and copy fixed-width arrays from metrics; manual OD support is gated by `AMD_DPM_FORCED_LEVEL_MANUAL` and newer SBIOS/firmware for CPU clock limits.
- Study notes: compare `vangogh_emit_legacy_clk_levels` vs `vangogh_emit_clk_levels` and the four GPU metrics exporters to understand firmware evolution. `vangogh_set_performance_level` is the main policy translation point for sysfs DPM modes.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.h`
- Purpose: minimal Vangogh public header exposing `vangogh_set_ppt_funcs` and defining hardcoded UMD pstate constants plus RLC power status values.
- Important symbols: `vangogh_set_ppt_funcs`, `VANGOGH_UMD_PSTATE_STANDARD_*`, `VANGOGH_UMD_PSTATE_PEAK_*`, `VANGOGH_UMD_PSTATE_MIN_SCLK_*`, `VANGOGH_UMD_PSTATE_MIN_MCLK_*`, `RLC_STATUS_OFF`, `RLC_STATUS_NORMAL`.
- Configuration role: these constants feed user-mode/profile clock selection logic in `vangogh_ppt.c`, especially emitted clock levels and performance mode handling.
- Dependencies: requires `struct smu_context` declaration from included headers elsewhere; no local includes beyond the include guard.
- Integration role: header companion for the Vangogh `ppt_funcs` implementation.
- Risks: values are static MHz/message encodings, so mismatches with firmware expectations would directly affect DPM/profile behavior.
- Study notes: useful as a quick reference for the fixed “standard/peak/min” policy targets used in Vangogh profile code.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu12/Makefile`
- Purpose: builds the SMU12 power-management subcomponent by listing the Renoir policy file and shared SMU12 support file.
- Important symbols: `SMU12_MGR = renoir_ppt.o smu_v12_0.o`, `AMD_SWSMU_SMU12MGR`, `AMD_POWERPLAY_FILES += ...`.
- Dependencies: assumes `$(AMD_SWSMU_PATH)` and `AMD_POWERPLAY_FILES` are defined by higher-level DRM/AMDGPU build logic.
- Integration role: this is the build-time manifest connecting SMU12 sources into the larger AMD powerplay object list.
- Risks: object ordering is simple but explicit; missing an ASIC file here would silently exclude its support from the build.
- Study notes: this file confirms subset structure for SMU12: one common layer (`smu_v12_0.c`) plus one ASIC/APU policy layer (`renoir_ppt.c`).

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu12/renoir_ppt.c`
- Purpose: Renoir-specific SMU12/APU policy implementation. It defines Renoir message/clock/table/workload mappings and implements DPM tables, sensors, watermarks, profile modes, fine-grained gfx overdrive, and GPU metrics export.
- Important symbols: `renoir_message_map`, `renoir_clk_map`, `renoir_table_map`, `renoir_workload_map`, `renoir_throttler_map`; init paths `renoir_init_smc_tables`, `renoir_set_fine_grain_gfx_freq_parameters`; policy/control functions `renoir_get_dpm_ultimate_freq`, `renoir_emit_clk_levels`, `renoir_force_clk_levels`, `renoir_set_performance_level`, `renoir_od_edit_dpm_table`, `renoir_read_sensor`, `renoir_get_gpu_metrics`; registration via `renoir_set_ppt_funcs`.
- Configuration and hardware coupling: clock behavior mixes firmware queries (`GetMinGfxclkFrequency`, `GetMaxGfxclkFrequency`) with table-derived levels; UMD pstate constants from `renoir_ppt.h` are used for profile modes; `renoir_get_smu_metrics_data` has IP-version and firmware-version dependent power-unit handling.
- Dependencies: uses shared SMU12 helpers from `smu_v12_0.c`, generic SMU common helpers, and SMU12 driver/firmware headers for `DpmClocks_t`, `SmuMetrics_t`, and message IDs.
- Integration role: installs a Renoir `pptable_funcs` implementation and maps, marking the device as an APU and selecting `SMU12_DRIVER_IF_VERSION`.
- Risks: several paths assume APU-specific behavior such as “all features enabled” because feature-mask export was absent; some helper calls in profile-setting code ignore return values; `renior_set_dpm_profile_freq` is misspelled and only loosely coordinated with caller logic; sensor values rely on subtle unit conversions.
- Study notes: `renoir_get_dpm_clk_limited` and `renoir_get_dpm_ultimate_freq` are the clock-model core. `renoir_get_smu_metrics_data` is the best place to understand exported telemetry semantics for Renoir.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu12/renoir_ppt.h`
- Purpose: Renoir header exposing the policy registration function and fixed UMD pstate constants.
- Important symbols: `renoir_set_ppt_funcs`, `RENOIR_UMD_PSTATE_GFXCLK`, `RENOIR_UMD_PSTATE_SOCCLK`, `RENOIR_UMD_PSTATE_FCLK`, `RENOIR_UMD_PSTATE_VCNCLK`.
- Configuration role: constants are consumed by Renoir performance-level and clock-level emission code as fixed policy targets.
- Dependencies: only the existence of `struct smu_context` from surrounding includes.
- Integration role: tiny API/config header paired with `renoir_ppt.c`.
- Risks: `RENOIR_UMD_PSTATE_VCNCLK` is a packed hex literal rather than plain MHz, which matters when reading `SetHardMinVcn`/`SetSoftMaxVcn` call sites.
- Study notes: keep this open when reading Renoir profile code; it explains why some clock settings are hardcoded instead of table-derived.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu12/smu_v12_0.c`
- Purpose: common SMU12 support layer used by Renoir-class ASIC code. It covers firmware-status checks, SDMA/GFX CGPG/GFXOFF control, SMC table teardown/default table push, mode2 reset, generic soft frequency limiting, driver table address programming, boot clock extraction from ATOM BIOS, and message-control initialization.
- Important symbols: `smu_v12_0_check_fw_status`, `smu_v12_0_powergate_sdma`, `smu_v12_0_set_gfx_cgpg`, `smu_v12_0_get_gfxoff_status`, `smu_v12_0_gfx_off_control`, `smu_v12_0_fini_smc_tables`, `smu_v12_0_set_soft_freq_limited_range`, `smu_v12_0_get_vbios_bootup_values`, `smu_v12_0_init_msg_ctl`.
- Configuration and hardware coupling: uses SMU12 MP/SMUIO register definitions and a hardcoded `smnMP1_FIRMWARE_FLAGS`; explicitly `#undef mmPWR_MISC_CNTL_STATUS` because some SMU12 ASICs use older offset tables.
- Dependencies: ATOM BIOS command/data-table helpers, AMDGPU register macros, `smu_cmn` messaging and table-update helpers.
- Integration role: shared backend beneath `renoir_ppt.c`; its functions are directly inserted into the Renoir `pptable_funcs` table.
- Risks: DPM limit handling is clock-type specific and only covers GFX/FCLK/UCLK/SOCCLK/VCLK; automatic-mode flag is accepted but not used; boot-clock probing ignores return values from several ATOM queries after the main firmware table parse succeeds.
- Study notes: this file is much smaller than `smu_v11_0.c`; it is a thin common substrate, with most policy logic pushed into `renoir_ppt.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/Makefile`
- Purpose: build manifest for SMU13 support objects.
- Important symbols: `SMU13_MGR` lists `smu_v13_0.o` plus multiple ASIC-specific policy files including `aldebaran_ppt.o`, `yellow_carp_ppt.o`, and several `smu_v13_0_x_ppt.o` variants; `AMD_SWSMU_SMU13MGR` and `AMD_POWERPLAY_FILES += ...` attach them to the driver build.
- Dependencies: top-level AMDGPU build variables and `$(AMD_SWSMU_PATH)`.
- Integration role: build-time inventory showing SMU13’s split between a shared core and many ASIC-specific frontends.
- Risks: this file is the source of truth for which SMU13 ASIC implementations are compiled; omissions here become missing runtime support.
- Study notes: useful to place `aldebaran_ppt.c` in context: it is one of several SMU13 policy modules, not the common layer.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu13/aldebaran_ppt.c`
- Purpose: Aldebaran-specific SMU13 dGPU/HBM policy layer. It defines extensive message, clock, feature, and table mappings; manages pptable ingestion; sets DPM/thermal/power behavior; exports telemetry and ECC info; handles mode resets, I2C-over-SMU, XGMI PLPD policy, and bad-page/channel reporting.
- Important symbols: mapping tables `aldebaran_message_map`, `aldebaran_clk_map`, `aldebaran_feature_mask_map`, `aldebaran_table_map`, `aldebaran_throttler_map`; init/setup functions `aldebaran_tables_init`, `aldebaran_allocate_dpm_context`, `aldebaran_setup_pptable`, `aldebaran_set_default_dpm_table`, `aldebaran_populate_umd_state_clk`; telemetry/control functions `aldebaran_get_smu_metrics_data`, `aldebaran_emit_clk_levels`, `aldebaran_read_sensor`, `aldebaran_get_gpu_metrics`, `aldebaran_get_ecc_info`, `aldebaran_set_soft_freq_limited_range`, `aldebaran_usr_edit_dpm_table`; platform extras `aldebaran_i2c_xfer`, `aldebaran_mode1_reset`, `aldebaran_mode2_reset`, `aldebaran_send_hbm_bad_channel_flag`; registration via `aldebaran_set_ppt_funcs`.
- Configuration and ABI details: firmware-version gates are prominent (`SUPPORT_ECCTABLE_*`, bad-channel support, reset message support, BTC behavior); pptable handling copies VBIOS `smc_pptable` then appends ATOM `smc_dpm_info` data; GPU metrics use `gpu_metrics_v1_3`; ECC export supports two table layouts.
- Dependencies: shared SMU13 helpers, AMDGPU DPM/RAS/XGMI subsystems, ATOM BIOS helpers, NBIO/THM/MP register headers, Linux I2C and PCI interfaces, KFD throttle notifications.
- Integration role: one of the richest `pptable_funcs` providers in the tree, combining generic SMU13 services with Aldebaran-only policies for HBM, multi-die behavior, deterministic clocks, ECC, and board power calibration.
- Risks: behavior differs for primary vs secondary die, SR-IOV VF vs bare metal, and many firmware-version cutoffs; I2C transport is encoded through SMU tables and command packing, so message formatting errors would be low-level and hard to debug; several power/thermal values are intentionally unavailable on non-primary dies.
- Study notes: follow the lifecycle `aldebaran_setup_pptable` -> `aldebaran_set_default_dpm_table` -> `aldebaran_populate_umd_state_clk` to understand clock-policy initialization. For runtime observability, `aldebaran_get_smu_metrics_data`, `aldebaran_get_gpu_metrics`, and `aldebaran_get_ecc_info` are the main interfaces.
