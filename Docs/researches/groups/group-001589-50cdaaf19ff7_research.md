## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_powertune.c`
- Purpose: Vega10 power-tuning and power-containment implementation. It hardcodes register programming tables for DIDT/EDC/CAC/PSM modes, toggles the matching SMU features, initializes SMC PPTable power limits, and exposes runtime power-limit / overdrive control hooks.
- Important symbols/configuration: large `static const struct vega10_didt_config_reg ...[]` tables encode register `offset/mask/shift/value` sequences, terminated by `0xFFFFFFFF`. Runtime entry points are `vega10_enable_didt_config`, `vega10_disable_didt_config`, `vega10_initialize_power_tune_defaults`, `vega10_enable_power_containment`, `vega10_disable_power_containment`, `vega10_set_power_limit`, and `vega10_power_control_set_level`.
- Core helpers: `vega10_program_didt_config_registers()` writes indirect DIDT/GC_CAC/SE_CAC registers by read-modify-write; `vega10_program_gc_didt_config_registers()` does the same for direct MMIO GC registers; `vega10_didt_set_mask()` enables/disables per-block DIDT/EDC bits based on `PP_CAP(...)` capability flags and optionally sends `PPSMC_MSG_ConfigureGfxDidt`.
- Mode selection: `registry_data.didt_mode` maps mode `0` to CAC-driven SE DIDT, `2` to PSM GC DIDT, `3` to SE EDC, `1/4/5` to PSM GC EDC, and `6` to SE EDC force-stall. After successful programming, the code toggles the `GNLD_DIDT` SMU feature bitmap.
- Dependencies/integration: tightly coupled to `pp_hwmgr`, `vega10_hwmgr`, SMU messaging (`smum_send_msg_to_smc*`, `vega10_enable_smc_features`), indirect register access via CGS, GRBM broadcast indexing, and RLC safe-mode transitions. `vega10_initialize_power_tune_defaults()` consumes `phm_ppt_v2_information->tdp_table` and populates the SMC `PPTable_t`.
- Risks: most enable/disable helpers accumulate `result` but still return `0`, so register-programming failures can be silently dropped. The file is dominated by magic constants with no semantic comments beyond block labels, making hardware retuning brittle. The sentinel-table model makes accidental truncation or malformed entries catastrophic. `vega10_program_gc_didt_config_registers()` has no null-table assertion unlike the indirect helper.
- Study notes: this file is effectively a policy layer between BIOS-derived limits and hardcoded hardware tuning presets. The DIDT tables are static silicon tuning data, while power-containment paths are the dynamic runtime knobs.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_powertune.h`
- Purpose: public interface and small type definitions for Vega10 power-tune / DIDT support.
- Important symbols/configuration: `enum vega10_pt_config_reg_type`, `enum vega10_didt_config_reg_type`, feature-bit macros `POWERCONTAINMENT_FEATURE_*`, and record layouts `struct vega10_pt_config_reg`, `struct vega10_didt_config_reg`, `struct vega10_pt_defaults`.
- Integration role: declares the functions implemented in `vega10_powertune.c`, including power containment, DIDT enable/disable, and PPTable initialization hooks.
- Dependencies: depends on `struct pp_hwmgr` and shared PowerPlay type definitions from the wider hwmgr layer.
- Risks: this header exposes ABI-like struct layouts used for register tables; field ordering matters. `vega10_pt_defaults` is declared here but not used in the visible subset.
- Study notes: `vega10_pt_config_reg_type` and `vega10_didt_config_reg_type` separate direct MMIO / SMC-indirect concepts from DIDT-specific indirect register spaces.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_pptable.h`
- Purpose: packed BIOS/firmware PowerPlay table schema for Vega10. This is the binary contract used when parsing VBIOS PPTable contents.
- Important symbols/configuration: `#pragma pack(push, 1)` forces exact on-wire layout. `ATOM_Vega10_POWERPLAYTABLE` is the top-level table with offsets to all subtables. Numerous revisioned subtable structs exist for fan control and power tune (`_Fan_Table`, `_Fan_Table_V2`, `_Fan_Table_V3`, `_PowerTune_Table`, `_V2`, `_V3`), plus flexible-array dependency tables for clocks, voltages, PCIe, states, and hard limits.
- Dependencies/integration: consumed directly by `vega10_processpptables.c` through offset arithmetic and `le16_to_cpu` / `le32_to_cpu` decoding. Macros such as `ATOM_VEGA10_PP_PLATFORM_CAP_*` and classification flags feed platform-cap setup and power-state classification.
- Risks: every offset and revision field is ABI-critical. Flexible array members and packed structs make mis-sized reads easy if offsets or revisions are wrong. The file assumes little-endian encoded firmware data and requires all consumers to convert fields explicitly.
- Study notes: this header is the schema source of truth for Vega10 PPTable parsing. The multiple revisioned fan/powertune structs explain the revision checks in the parser.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_processpptables.c`
- Purpose: parses the Vega10 PowerPlay table from VBIOS/firmware into runtime `phm_ppt_v2_information` structures and platform capabilities.
- Important symbols/configuration: `get_powerplay_table()` caches the raw table in `hwmgr->soft_pp_table`; `check_powerplay_tables()` validates minimum structure presence; `set_platform_caps()` maps BIOS capability bits to `PHM_PlatformCaps_*`; `vega10_pptable_funcs` exposes init/fini callbacks.
- Parsing flow: `vega10_pp_tables_initialize()` allocates `hwmgr->pptable`, fetches the BIOS PPTable, validates it, initializes thermal settings, overdrive limits, extended dependency tables, and DPM2 parameters. `vega10_pp_tables_uninitialize()` frees the allocated derived tables.
- Table conversion helpers: `get_*_dependency_table()` routines convert packed atom tables into heap-allocated runtime clock/voltage tables. `get_tdp_table()` handles power-tune revisions 5/6/else(V3), including I2C line translation through `get_scl_sda_value()`. `get_pcie_table()` trims entries to the number of GFXCLK levels. `get_hard_limits()` currently always uses `entries[0]`.
- Dependencies/integration: depends on Atom BIOS table access (`smu_atom_get_data_table`, `GetIndexIntoMasterDataTable`), Linux allocation helpers (`kzalloc_flex`, `kzalloc`, `kfree`), PCI IDs for one DCEFCLK workaround, and runtime PowerPlay state/capability containers in `pp_hwmgr`.
- Risks: parsing is offset-based and trusts many subtable offsets after only minimal top-level validation. `vega10_get_powerplay_table_entry()` checks `entry_index <= ucNumEntries` but then indexes `states[entry_index]`, which looks off-by-one for zero-based arrays. `get_vddc_lookup_table()` allocates `max_levels` entries but sets `count` to firmware `ucNumEntries` without checking it fits. The DCEFCLK “pioneer cards” workaround mutates table shape based on PCI device/revision IDs.
- Study notes: this file is the bridge from packed BIOS data to the higher-level hwmgr runtime model. Most later thermal/powertune code relies on the derived `tdp_table`, dependency tables, and capability bits produced here.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_processpptables.h`
- Purpose: small companion header for PPTable parsing support.
- Important symbols/configuration: `enum Vega10_I2CLineID` defines firmware-encoded I2C line IDs; `Vega10_I2C_*` macros map them to concrete SCL/SDA identifiers; exports `vega10_pptable_funcs`, table-entry accessors, and `vega10_baco_set_cap()`.
- Integration role: shared definitions used by `vega10_processpptables.c`, especially for translating PPTable power-tune I2C line fields into runtime line numbers.
- Dependencies: includes `hwmgr.h` for `pp_hwmgr`, `pp_power_state`, and `pp_table_func`.
- Risks: this header is part of the firmware-decoding boundary; wrong line constants would silently misroute thermal/VR/PLX I2C wiring metadata.
- Study notes: the I2C line constants are not generic Linux I2C IDs; they are Vega10-specific firmware encodings and runtime aliases.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_thermal.c`
- Purpose: Vega10 thermal and fan-control implementation. It handles temperature reads, alert programming, fan speed reads/writes in PWM or RPM, and SMU-backed fan control setup.
- Important symbols/configuration: entry points include `vega10_thermal_get_temperature`, `vega10_start_thermal_controller`, `vega10_thermal_stop_thermal_controller`, `vega10_fan_ctrl_*`, and `vega10_enable_mgpu_fan_boost`. Internal helpers manage SMU feature toggling for `GNLD_FAN_CONTROL` and `GNLD_FW_CTF`.
- Fan control behavior: PWM reads derive an 0..255 value from `FDO_PWM_DUTY / FMAX_DUTY100`; RPM reads use either `PPSMC_MSG_GetCurrentRpm` or a tachometer-period formula. Manual PWM/RPM writes force static mode and disable SMU fan control first when microcode fan control is active. Reset restores either SMC control or default register mode.
- Thermal setup: `vega10_thermal_set_temperature_range()` bounds alert limits using firmware limits from `tdp_table` and programs `mmTHM_THERMAL_INT_CTRL`. `vega10_thermal_initialize()` configures tach edges-per-rev and PWM response rate. `vega10_thermal_enable_alert()` / `disable_alert()` toggle the firmware CTF SMU feature and interrupt enables.
- Dependencies/integration: uses THM SOC15 registers, `PPTable_t` fan fields in the SMC state table, `smum_smc_table_manager()` to push updated fan tables, and parser-produced `tdp_table`/fan parameters in `hwmgr->thermal_controller`.
- Risks: mixed unit conventions require care: PWM APIs use 0..255, RPM limits come from firmware tables, and temperatures are scaled by `PP_TEMPERATURE_UNITS_PER_CENTIGRADES`. `vega10_fan_ctrl_set_default_mode()` writes `hwmgr->tmin << SHIFT` into `REG_SET_FIELD`, which already expects an unshifted field value, so this path merits scrutiny. Several helpers ignore SMU message return codes and return `0` unconditionally.
- Study notes: the file supports two fan-control models simultaneously: direct register programming and SMU microcode fan control. The runtime path chosen depends on platform caps and SMU feature support detected earlier.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_thermal.h`
- Purpose: public thermal/fan-control interface for Vega10.
- Important symbols/configuration: `struct vega10_temperature` groups multiple sensor classes; alert and temperature bound macros define expected ranges; `FDO_PWM_MODE_STATIC` and `FDO_PWM_MODE_STATIC_RPM` match hardware fan-control modes.
- Integration role: exposes the fan-control and thermal-controller functions implemented in `vega10_thermal.c`.
- Dependencies: includes `hwmgr.h` for shared PowerPlay types such as `pp_hwmgr`, `phm_fan_speed_info`, and `PP_TemperatureRange`.
- Risks: this header reflects hardware-specific mode values and temperature limits; consumers must keep units straight with the implementation.
- Study notes: `struct vega10_temperature` is declared here but the visible `.c` file only reads edge temperature directly.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_baco.c`
- Purpose: Vega12 BACO entry/exit sequencing. It programs register-command tables to move the GPU into or out of BACO low-power state.
- Important symbols/configuration: four `static const struct soc15_baco_cmd_entry` tables define the sequence: `pre_baco_tbl`, `enter_baco_tbl`, `exit_baco_tbl`, and `clean_baco_tbl`. `vega12_baco_set_state()` is the single exported control function.
- Control flow: the function queries current state with `smu9_baco_get_state()`, skips if already in target state, then for BACO-in tries a hardware pre-sequence, sends `PPSMC_MSG_EnterBaco`, and programs the enter table. For BACO-out it enforces a 20 ms delay before programming exit and cleanup tables.
- Dependencies/integration: depends on SOC15 BACO helpers (`soc15_baco_program_registers`), SMU BACO state helpers (`smu9_baco_get_state`), Vega12 register headers, and `PPSMC_MSG_EnterBaco`.
- Risks: the success/error logic is non-obvious because it treats a nonzero return from `soc15_baco_program_registers()` as the condition to continue into fallback/next steps, then often returns `0` from inside those branches. That makes the intended meaning of helper return codes important. The table-driven sequencing is hardware-sensitive and packed with magic register fields.
- Study notes: this file is a concise example of AMD’s command-table style for power-state transitions: the policy is tiny because the hardware script is encoded in static arrays.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_baco.h`
- Purpose: minimal public header for Vega12 BACO control.
- Important symbols/configuration: includes `smu9_baco.h` for `enum BACO_STATE` and declares `vega12_baco_set_state()`.
- Integration role: lets the rest of the Vega12 power-management stack request BACO in/out transitions through a single function.
- Dependencies: requires `pp_hwmgr` and BACO state definitions from the SMU9 BACO layer.
- Risks: none in the header itself beyond depending on the exact `enum BACO_STATE` contract.
- Study notes: the small surface area matches the implementation: all BACO complexity lives in the `.c` command tables, not the API.
