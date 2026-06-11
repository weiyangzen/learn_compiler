## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_powertune.c`
- Purpose: SMU7/Polaris/VegaM power-tuning control for DIDT, CAC, package power limit, and user TDP adjustment.
- Important symbols/config: large static `gpu_pt_config_reg` tables (`GCCACConfig_*`, `DIDTConfig_*`) encode per-ASIC register programming with `0xFFFFFFFF` sentinels; `DIDTBlock_Info` and `Polaris11_DIDTBlock_Info` build the SMC block-function bitfield.
- Key logic: `smu7_program_pt_config_registers()` is the generic register writer for direct, SMC-indirect, DIDT-indirect, and GC_CAC-indirect spaces; `smu7_enable_didt_config()` enters RLC safe mode, broadcasts per shader engine via `GRBM_GFX_INDEX`, programs tables by `chip_id`, then enables DIDT and Polaris11-specific DPM/MC-blackout workarounds.
- Dependencies/integration: tightly coupled to `pp_hwmgr`, `smu7_hwmgr`, CGS register IO, SMC messaging (`smum_send_msg_to_smc*`), AtomBIOS efuse reads, and platform capability bits like `PHM_PlatformCaps_*`.
- Risks/study notes: behavior is dominated by hard-coded register tables and ASIC/revision/vendor branches; the enable/disable flow is asymmetric (`smu7_enable_didt()` only sends `PPSMC_MSG_Didt_Block_Function` on enable); power-limit/TDP values are scaled (`n << 8`, `usTDP * 256`), so unit tracking matters.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_powertune.h`
- Purpose: companion header for SMU7 powertune/DIDT code.
- Important symbols/config: defines missing mask/shift constants for DIDT control/tuning fields, `POWERCONTAINMENT_FEATURE_*` bit flags, and a small set of indirect register offsets such as `ixGC_CAC_CNTL` and `ixDIDT_*_STALL_CTRL`.
- Dependencies/integration: provides the constants and public entry points consumed by `smu7_powertune.c` and other hwmgr code through `struct pp_hwmgr`.
- Risks/study notes: this is a thin ABI surface, so the main value is mapping magic constants used by the `.c` tables; the end comment `DGPU_POWERTUNE_H` does not match the actual guard macro, but that is cosmetic.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_thermal.c`
- Purpose: SMU7 thermal and fan-control implementation, covering temperature reads, fan PWM/RPM control, thermal alerts, and SMC-managed fan policy startup/shutdown.
- Important symbols/config: PWM is normalized to `0..255`; static fan modes use `FDO_PWM_MODE_STATIC` and `FDO_PWM_MODE_STATIC_RPM`; `smu7_thermal_get_temperature()` reads `CTF_TEMP` and clamps the “below valid range” flag to `SMU7_THERMAL_MAXIMUM_TEMP_READING`.
- Key logic: getters/setters convert between tach/PWM registers and user-visible values; `smu7_fan_ctrl_set_static_mode()` caches default fan mode/TMIN before forcing manual mode; `smu7_start_thermal_controller()` initializes tach/PWM response, programs alert thresholds, enables SMU thermal interrupts/AVFS, builds the fan table, and starts SMC fan control.
- Dependencies/integration: relies on `PHM_*_INDIRECT_FIELD` macros, `amdgpu_asic_get_xclk()`, SMU messages like `PPSMC_StartFanControl`, `PPSMC_MSG_EnableZeroRpm`, and hwmgr callbacks for max fan output.
- Risks/study notes: manual mode zeroes `TMIN` and depends on later restoration; several “no fan” paths return success rather than an error; `smu7_thermal_start_smc_fan_control()` ignores the return value from the underlying start call.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_thermal.h`
- Purpose: public declarations and constants for SMU7 thermal/fan code.
- Important symbols/config: alert masks, temperature min/max constants, and fan-control mode constants (`1` for static PWM, `5` for static RPM).
- Dependencies/integration: exposes the callable surface used by the SMU7 hardware-manager layer via `struct pp_hwmgr`, `phm_fan_speed_info`, and `PP_TemperatureRange`.
- Risks/study notes: mostly a declaration header; useful as the index of thermal entry points and the shared constants that make register programming in `smu7_thermal.c` readable.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu8_hwmgr.c`
- Purpose: full SMU8 hardware-manager backend for Carrizo/Stoney-class APUs, including boot-state construction, PPT patch/upload, DPM limit management, NB DPM policy, media power gating, sensor reads, and the exported `pp_hwmgr_func` vtable.
- Important symbols/config: `smu8_magic` guards casts to `struct smu8_power_state`; `smu8_get_*_level()` map requested clocks to table indices based on soft/hard min/max messages; `smu8_initialize_dpm_defaults()` seeds many policy knobs and platform caps.
- Key logic: `smu8_get_system_info_data()` parses Atom `IntegratedSystemInfo` rev 1.9 into `smu8_sys_info`; `smu8_upload_pptable_to_smu()` patches the SMU clock table from runtime dependency tables and PLL-divider queries; `smu8_update_sclk_limit()` and friends push updated limits to the SMC; `smu8_apply_state_adjust_rules()` decides NB P-state forcing from display/memory pressure; media/ACP power-gating paths coordinate IP block gating with SMC feature toggles.
- Dependencies/integration: deeply tied to Atom tables, `smum_send_msg_to_smc*`, powerplay dependency tables in `hwmgr->dyn_state`, `amdgpu_device_ip_set_*gating_state()`, and sysfs-facing helpers like `emit_clock_levels`.
- Risks/study notes: many helper calls ignore SMC return codes; `smu8_get_clock_by_type()` trusts `smu8_get_max_sclk_level()` when indexing tables, so table-count mismatches would be hazardous; `smu8_init_dynamic_state_adjustment_rule_settings()` ignores its `disp_voltage_table` argument; this file is the central control-flow hub for SMU8.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu8_hwmgr.h`
- Purpose: internal data model for the SMU8 backend.
- Important symbols/config: defines hardware limits (`SMU8_NUM_NBPSTATES`, `SMU8_MAX_HARDWARE_POWERLEVELS`), DPM state/action enums, `smu8_sys_info`, `smu8_power_level`, `smu8_power_state`, `cc6_settings`, and the large `smu8_hwmgr` backend state block.
- Dependencies/integration: layout is consumed directly by `smu8_hwmgr.c`; the `magic` field in `smu8_power_state` is part of its runtime type-checking convention.
- Risks/study notes: this header is effectively the private ABI for SMU8 power management; many mutable fields are shared across routines, so understanding lifecycle and ownership is essential before changing policy logic.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu9_baco.c`
- Purpose: minimal BACO support/state query helpers for SMU9/SOC15 hardware.
- Important symbols/config: `smu9_get_bamaco_support()` checks `PHM_PlatformCaps_BACO`, probes raw MMIO addresses `0x12074/0x12075`, then inspects `mmRCC_BIF_STRAP0` for `STRAP_PX_CAPABLE`; `smu9_baco_get_state()` reads `mmBACO_CNTL`.
- Dependencies/integration: depends on SOC15/NBIF register definitions and returns `BACO_SUPPORT` / `enum BACO_STATE` for higher-level power code.
- Risks/study notes: the function name `get_bamaco_support` looks like a typo; the raw probe addresses are undocumented in this file, so they deserve careful cross-checking against hardware docs before refactoring.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu9_baco.h`
- Purpose: header for the SMU9 BACO helpers.
- Important symbols/config: exposes `smu9_get_bamaco_support()` and `smu9_baco_get_state()`, and pulls in `common_baco.h` for BACO enums/definitions.
- Dependencies/integration: small bridge between generic hwmgr code and the SMU9 BACO implementation.
- Risks/study notes: carries the same “bamaco” naming typo as the implementation, which is a searchability/API cleanliness issue more than a functional one.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu_helper.c`
- Purpose: shared helper library for powerplay hwmgr code: VID/VDD conversions, PPT/voltage table copying and trimming, register polling, DPM-table utilities, EVV lookups, interrupt processing, Atom table access, and watermark serialization.
- Important symbols/config: `convert_to_vid()`/`convert_to_vddc()` use the standard 6.2V minus VID-step conversion; wait helpers spin on `hwmgr->usec_timeout`; `phm_trim_voltage_table()` deduplicates voltage entries; `smu9_register_irq_handlers()` registers thermal and GPIO19 CTF interrupts; `smu_set_watermarks_for_clocks_ranges()` fills a compact little-endian `watermarks` table.
- Dependencies/integration: this file sits under many generations, touching `pp_hwmgr`, AtomBIOS parsing, CGS register IO, amdgpu IRQ plumbing, delayed work, and orderly shutdown on critical thermal faults.
- Risks/study notes: `phm_get_lowest_enabled_level()` assumes `mask != 0`; IRQ registration allocates an `amdgpu_irq_src` with no visible teardown in this subset; error conventions vary (`-1`, `-ETIME`, `-EINVAL`); `VOLTAGE_SCALE` is an external compile-time dependency.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu_helper.h`
- Purpose: declaration/macro header for the shared helper layer.
- Important symbols/config: defines the packed watermark table structs, exposes helper prototypes, and provides the register-field macro family (`PHM_SET_FIELD`, `PHM_GET_FIELD`, `PHM_READ_*`, `PHM_WRITE_*`, `PHM_WAIT_*`) built around token-pasted register names and mask/shift macros.
- Dependencies/integration: foundational include for hwmgr code that needs field-level register IO or common voltage/DPM helpers; `phm_get_sysfs_buf()` is a small sysfs formatting utility.
- Risks/study notes: macro-heavy API hides side effects and requires register naming conventions to match exactly; the forward declaration `struct pp_wm_sets_with_clock_ranges_soc15;` does not match the actual function prototype type `struct dm_pp_wm_sets_with_clock_ranges_soc15`; `phm_cf_want_microcode_fan_ctrl()` is declared here but not implemented in the visible subset.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/tonga_baco.c`
- Purpose: hard-coded BACO entry/exit sequencing for Tonga-family SMU7-era GPUs, including Topaz/Iceland-specific variants.
- Important symbols/config: static `baco_cmd_entry` tables (`gpio_tbl`, `enable_fb_req_rej_tbl`, `use_bclk_tbl`, `turn_off_plls_tbl`, `enter_baco_tbl`, `exit_baco_tbl`, cleanup tables) encode direct register writes, read-modify-writes, waits, and delays.
- Key logic: `tonga_baco_set_state()` checks current BACO state via `smu7_baco_get_state()`, skips no-op transitions, then executes different command-table sequences for entering or exiting BACO; Topaz gets reduced GPIO/cleanup tables and an explicit `20ms` exit delay.
- Dependencies/integration: depends on register definition headers from GMC/BIF/DCE/SMU blocks plus external helpers `baco_program_registers()` and `smu7_baco_get_state()`.
- Risks/study notes: the control flow is easy to misread because `baco_program_registers()` return semantics are not obvious from this subset, yet they directly drive whether the function returns `0` or falls through to `-EINVAL`; these tables are pure hardware scripts, so any edit needs register-spec validation rather than normal software reasoning.
