## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_hwmgr.c`
Purpose: main Vega12 PowerPlay hardware-manager implementation. It allocates `struct vega12_hwmgr`, initializes SMU feature metadata, uploads the SMU PPTable, builds runtime DPM tables, mediates clocks/thermal/fan/power-gating/sysfs sensor requests, and publishes the `pp_hwmgr_func` vtable via `vega12_hwmgr_init()`.

Important symbols/configuration:
- Static PCIe helpers: `smnPCIE_LC_SPEED_CNTL`, `smnPCIE_LC_LINK_WIDTH_CNTL`, `link_width[]`, `link_speed[]`.
- Initialization path: `vega12_hwmgr_backend_init()`, `vega12_init_dpm_defaults()`, `vega12_enable_dpm_tasks()`, `vega12_init_smc_table()`, `vega12_setup_default_dpm_tables()`.
- Capability/registry defaults: `vega12_set_default_registry_data()` and `vega12_set_features_platform_caps()`.
- DPM programming: `vega12_upload_dpm_min_level()`, `vega12_upload_dpm_max_level()`, `vega12_force_clock_level()`, `vega12_apply_clocks_adjust_rules()`.
- Telemetry/sensors: `vega12_get_metrics_table()`, `vega12_read_sensor()`, `vega12_get_gpu_metrics()`.
- Integration vtable: `static const struct pp_hwmgr_func vega12_hwmgr_funcs`.

Dependencies:
- Strongly coupled to SMU messaging/table APIs: `smum_send_msg_to_smc*`, `smum_smc_table_manager`, `vega12_enable_smc_features`, `vega12_get_enabled_smc_features`.
- Consumes VBIOS/PPT data from `pp_atomfwctrl_*` and `struct phm_ppt_v3_information`.
- Relies on thermal/fan/BACO helpers from `vega12_thermal.*`, `vega12_baco.h`, IRQ helpers, and register macros from `vega12_inc.h`.

Integration role:
- This is the runtime policy layer between generic powerplay (`pp_hwmgr`) and Vega12-specific SMU firmware.
- It translates driver policy/display constraints/sysfs requests into SMU commands and cached DPM state.

Risks:
- Several stubs return success without behavior: `vega12_set_private_data_based_on_pptable()`, `vega12_odn_initialize_default_settings()`, `vega12_patch_boot_state()`, `vega12_get_performance_level()`, clock-with-voltage query, DAL power level.
- `vega12_populate_umdpstate_clocks()` indexes `dpm_levels[count]` for peak clocks, which looks off-by-one.
- `vega12_force_clock_level()` validates `PP_SOCCLK`/`PP_DCEFCLK` masks but not `PP_SCLK`/`PP_MCLK` bounds.
- Metrics cache is only 1 ms; callers relying on fresher values must bypass cache explicitly.

Study notes:
- Read as a sequence: backend init -> SMU feature mask setup -> PPTable upload -> SMU enable -> default DPM table construction.
- The code stores frequencies in mixed units; many SMU replies are MHz-like values later multiplied by `100` or `1000`.
- Sysfs-visible behavior is concentrated in `read_sensor`, `emit_clock_levels`, `get_ppfeature_status`, and forced-level handlers.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_hwmgr.h`
Purpose: central Vega12 private data/model header. It defines feature indices, DPM table/state types, registry knobs, SMC table cache containers, and the backend struct used by `vega12_hwmgr.c`.

Important symbols/configuration:
- Feature enum `GNLD_*` ending at `GNLD_FEATURES_MAX`; this index space is used everywhere for `smu_features[]`.
- Core state types: `vega12_dpm_level`, `vega12_dpm_state`, `vega12_single_dpm_table`, `vega12_dpm_table`.
- Cached firmware-facing tables: `struct vega12_smc_state_table` containing `PPTable_t`, `Watermarks_t`, `SmuMetrics_t`, `OverDriveTable_t`, etc.
- Policy knobs: `struct vega12_registry_data`.
- Main backend: `struct vega12_hwmgr`.
- Constants controlling pseudo/default policy such as `VEGA12_UMD_PSTATE_*`, `MAX_REGULAR_DPM_NUMBER`, default alpha values, voltage-control modes.

Dependencies:
- Pulls in `vega12/smu9_driver_if.h` for firmware ABI structs and `ppatomfwctrl.h` for voltage tables.
- Assumes external core types from `hwmgr.h`.

Integration role:
- Acts as the shared contract between the runtime manager, thermal code, and PPTable parser.
- Encodes the firmware ABI-adjacent in-memory layout the driver uses before SMU upload/export.

Risks:
- Registry struct contains many flags that are never obviously initialized in the visible code path; behavior can silently depend on zeroed allocation plus selective assignment.
- Duplicate macro definitions for `PPVEGA12_VEGA12DISPLAYVOLTAGEMODE_DFLT` and `PPREGKEY_VEGA12QUADRATICEQUATION_DFLT`.
- `SMC_DPM_FEATURES` and some fields appear unused in the visible subset, which can hide dead or incomplete paths.

Study notes:
- Keep the `GNLD_*` enum aligned mentally with `ppfeature_name[]` and `FEATURE_*_BIT` assignments in `vega12_init_dpm_defaults()`.
- `vega12_hwmgr` is the authoritative map of cached state: DPM tables, watermarks, sensor cache, boot clocks, and fan/overdrive data all live here.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h`
Purpose: thin register-include aggregator for Vega12-specific hardware blocks.

Important symbols/configuration:
- Includes register offset/default/mask headers for `THM`, `MP`, `GC`, and `NBIO` IP blocks.

Dependencies:
- Entirely dependent on generated `asic_reg/...` headers.

Integration role:
- Lets implementation files include one Vega12 umbrella header instead of block-specific register headers.

Risks:
- No guards beyond the header guard; correctness depends on matching ASIC/IP version headers (`thm_9_0`, `gc_9_2_1`, `nbio_6_1`).
- ABI/register mismatch here would propagate widely because thermal, PCIe, and SMU-control code all include it.

Study notes:
- This file is purely compile-time wiring; the interesting behavior is in the register users such as `vega12_thermal.c` and PCIe helpers in `vega12_hwmgr.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_pptable.h`
Purpose: defines the ATOM BIOS PowerPlay table wrapper for Vega12 and its overdrive/clock enum IDs.

Important symbols/configuration:
- `ATOM_VEGA12_ODSETTING_ID` enumerates BIOS overdrive fields such as `GFXCLKFMAX`, `UCLKFMAX`, fan limits, and `POWERPERCENTAGE`.
- `ATOM_VEGA12_PPCLOCK_ID` enumerates BIOS-visible clock domains.
- `ATOM_Vega12_POWERPLAYTABLE` packs BIOS metadata, platform caps, thermal controller type, power limits, min/max powersaving clocks, OD ranges, and embedded `PPTable_t smcPPTable`.
- `ATOM_VEGA12_TABLE_REVISION_VEGA12` gates format compatibility.

Dependencies:
- Uses ATOM/firmware scalar typedefs and `PPTable_t` from the SMU driver interface.

Integration role:
- Bridges VBIOS-provided PowerPlay data into the runtime `phm_ppt_v3_information`/SMU PPTable flow parsed in `vega12_processpptables.c`.

Risks:
- `#pragma pack(push, 1)` means layout is ABI-critical; any field drift would break BIOS parsing.
- Mixed host/firmware endianness expectations require explicit `le16_to_cpu`/`le32_to_cpu` at use sites.

Study notes:
- The embedded `smcPPTable` is the firmware-facing payload later copied into `data->smc_state_table.pp_table` and uploaded to the SMU.
- The OD settings arrays are index-addressed by the enum, not by named struct fields.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_processpptables.c`
Purpose: parses/caches the Vega12 VBIOS PowerPlay table, sets platform capabilities, copies limits into generic powerplay structures, and builds the SMU PPTable blob used by runtime code.

Important symbols/configuration:
- Table discovery/cache: `get_powerplay_table()`.
- Validation: `check_powerplay_tables()`.
- Capability mapping: `set_platform_caps()`.
- VBIOS->SMU PPTable augmentation: `append_vbios_pptable()`.
- Main parser: `init_powerplay_table_information()`.
- Lifecycle entrypoints: `vega12_pp_tables_initialize()`, `vega12_pp_tables_uninitialize()`, and exported `vega12_pptable_funcs`.

Dependencies:
- BIOS helpers: `smu_atom_get_data_table`, `pp_atomfwctrl_get_smc_dpm_information`.
- Generic powerplay alloc/copy helpers: `phm_copy_*`, `phm_cap_set/unset`.
- Consumes `ATOM_Vega12_POWERPLAYTABLE` and fills `struct phm_ppt_v3_information`.

Integration role:
- This is the front-end before `vega12_hwmgr.c` runtime initialization; it prepares `hwmgr->pptable` and allocates the `smc_pptable` buffer later uploaded by `vega12_init_smc_table()`.

Risks:
- `append_vbios_pptable()` is a long field-by-field copy, so firmware-struct drift is easy to miss.
- Duplicate assignment to `ppsmc_pptable->Vr2_I2C_address`.
- `hwmgr->soft_pp_table` caches a raw table pointer with size; lifetime assumptions depend on firmware data stability.
- Uninitialize path assumes `hwmgr->pptable` is valid and partially initialized.

Study notes:
- The parser mixes two data channels: static ATOM PowerPlay table contents plus dynamic SMC DPM parameters from atomfwctrl.
- Overdrive limits, power limits, and software shutdown temp are surfaced here for later thermal and UI logic.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_processpptables.h`
Purpose: small header exposing Vega12 PPTable parser hooks and I2C line identifiers/constants.

Important symbols/configuration:
- `enum Vega12_I2CLineID` symbolic BIOS/board line IDs.
- Numeric pin constants like `Vega12_I2C_DDC1DATA`, `Vega12_I2C_SCL`.
- `extern const struct pp_table_func vega12_pptable_funcs`.

Dependencies:
- Only includes `hwmgr.h`.

Integration role:
- Declares the parser vtable consumed by `vega12_hwmgr_init()`.
- The I2C constants appear to support board/VR/liquid sensor PPTable interpretation, though no visible consumer in this subset uses them directly.

Risks:
- Mostly declarative; stale pin constants would only surface indirectly when board wiring/PPTable logic expects them.

Study notes:
- The header is lightweight; the meaningful runtime behavior is in the `.c` parser implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_thermal.c`
Purpose: Vega12 thermal/fan control implementation. It reads edge temperature registers, programs thermal interrupt thresholds, enables/disables alerts, proxies current RPM reads through SMU, and starts/stops SMC fan control.

Important symbols/configuration:
- Sensor read helpers: `vega12_get_current_rpm()`, `vega12_thermal_get_temperature()`.
- Fan capability/reporting API: `vega12_fan_ctrl_get_fan_speed_info()`, `vega12_fan_ctrl_get_fan_speed_rpm()`, reset/start/stop fan control functions.
- Alert programming: `vega12_thermal_set_temperature_range()`, `vega12_thermal_enable_alert()`, `vega12_thermal_disable_alert()`.
- Thermal startup sequence: `vega12_start_thermal_controller()`.

Dependencies:
- Uses THM register macros via `vega12_inc.h` and `soc15_common.h`.
- Uses SMU messages like `PPSMC_MSG_GetCurrentRpm` and `PPSMC_MSG_SetFanTemperatureTarget`.
- Reads shutdown temperature from `struct phm_ppt_v3_information`.

Integration role:
- Connected into the main hwmgr vtable for temperature sensors, fan info/reset, controller start/stop, and alert disable.
- The fan target comes from the already-uploaded `data->smc_state_table.pp_table`.

Risks:
- `vega12_enable_fan_control_feature()` and `vega12_disable_fan_control_feature()` are compiled out, so start/stop paths effectively succeed without toggling SMU feature state.
- Temperature read path only returns edge temp from `mmCG_MULT_THERMAL_STATUS`; hotspot/HBM come from metrics elsewhere.
- Range programming clamps to software shutdown temp and hardcoded alert min/max; incorrect PPT values directly affect alert behavior.

Study notes:
- Thermal policy is split: register-based edge alerting here, richer telemetry via SMU metrics in `vega12_hwmgr.c`.
- Fan control is thin and firmware-centric; the driver mostly selects modes and target temperature.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_thermal.h`
Purpose: thermal/fan public header for Vega12 support code.

Important symbols/configuration:
- `struct vega12_temperature` container for multiple sensor domains.
- Alert and temperature range macros: `VEGA12_THERMAL_*`.
- Fan PWM mode constants `FDO_PWM_MODE_STATIC` and `FDO_PWM_MODE_STATIC_RPM`.
- Extern declarations for thermal and fan-control entrypoints.

Dependencies:
- Includes only `hwmgr.h`.

Integration role:
- Shared declaration surface used by `vega12_hwmgr.c` and any other Vega12 powerplay modules needing thermal services.

Risks:
- `struct vega12_temperature` is declared but not visibly used in this subset.
- Header exposes APIs whose internals are partly stubbed/no-op in the `.c`, so interface completeness overstates implemented behavior.

Study notes:
- This file is mostly an API list; behavior details live in `vega12_thermal.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_baco.c`
Purpose: Vega20 BACO/BAMACO state management implementation. It detects support, reads current BACO state, enters/exits BACO through SMU messages, applies a small register cleanup table on exit, and exposes a VDCI flush workaround.

Important symbols/configuration:
- Static cleanup register script `clean_baco_tbl`.
- Support probe: `vega20_get_bamaco_support()`.
- State read/write: `vega20_baco_get_state()`, `vega20_baco_set_state()`.
- Workaround path: `vega20_baco_apply_vdci_flush_workaround()`.

Dependencies:
- Uses raw and SOC15 register accessors, `soc15_baco_program_registers`, SMU messages from `vega20_ppsmc.h`, and RAS context from `amdgpu_ras.h`.
- Depends on `PHM_PlatformCaps_BACO` being set elsewhere.

Integration role:
- Hardware power-state helper for Vega20, analogous to the BACO hooks referenced from Vega12 hwmgr via a different implementation file.
- Encapsulates ASIC-specific low-power entry/exit sequencing.

Risks:
- Hardware magic values are largely opaque: direct `RREG32(0x17569)` strap test and `0x80000000` in `THM_BACO_CNTL`.
- Behavior changes depending on RAS enablement; the `EnterBaco` parameter differs between normal and RAS-enabled paths.
- Exit path treats failure of `soc15_baco_program_registers()` as `!ret`, which implies unusual success semantics and is easy to misread.

Study notes:
- This file is a good reference for BACO sequencing style: query current state first, delegate actual transition to SMU, then clean up NBIF scratch registers on exit.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_baco.h`
Purpose: public header for Vega20 BACO helpers.

Important symbols/configuration:
- Declares `vega20_get_bamaco_support()`, `vega20_baco_get_state()`, `vega20_baco_set_state()`, and `vega20_baco_apply_vdci_flush_workaround()`.

Dependencies:
- Includes `hwmgr.h` and `common_baco.h` for `enum BACO_STATE`.

Integration role:
- Exposes the BACO control surface used by higher-level Vega20 power management code.

Risks:
- Minimal declarative header; correctness depends entirely on the implementation and shared `BACO_STATE` ABI.

Study notes:
- Pair with `vega20_baco.c`; this file only defines the callable interface.
