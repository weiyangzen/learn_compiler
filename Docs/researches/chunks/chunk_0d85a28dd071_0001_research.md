# Chunk Research: chunk_0d85a28dd071_0001

Source path: `sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.c`  
Line range: 1-7997

## Scope And Role

This chunk contains almost the entire Southern Islands legacy DPM implementation for AMDGPU, stopping inside `si_dpm_early_init()` before the callback tables and IRQ registration tail of the file. It defines the SMC firmware names, PowerPlay/ATOM table unions, chipset-specific PowerTune/CAC/DTE constant tables, most helper routines for voltage/clock/state conversion, and the main software/hardware DPM lifecycle callbacks.

The code is centered on translating BIOS PowerPlay state data and runtime display/media constraints into SMC state tables, memory controller tables, voltage tables, fan tables, and SMC messages for SI ASICs: Tahiti, Pitcairn, Verde, Oland, and Hainan.

## APIs And Entry Points In This Chunk

- `si_dpm_sw_init()`, `si_dpm_sw_fini()`, `si_dpm_hw_init()`, `si_dpm_hw_fini()`, `si_dpm_suspend()`, and `si_dpm_resume()` are the main IP block lifecycle functions visible in this chunk.
- `si_dpm_late_init()` refreshes thermal thresholds after DPM is enabled.
- `si_dpm_pre_set_power_state()`, `si_dpm_set_power_state()`, and `si_dpm_post_set_power_state()` implement the legacy DPM state transition sequence.
- `si_dpm_force_performance_level()`, `si_dpm_get_sclk()`, `si_dpm_get_mclk()`, `si_dpm_get_temp()`, fan PWM helpers, and debug print helpers provide power-management callbacks later wired through `si_dpm_funcs`.
- `si_dpm_set_interrupt_state()` and `si_dpm_process_interrupt()` implement thermal IRQ enable/disable and interrupt work scheduling for legacy IRQ source IDs 230 and 231.
- `si_dpm_init_microcode()` selects and requests the `*_smc.bin` firmware image based on ASIC type, PCI device, and revision.
- `si_dpm_init()` allocates `struct si_power_info`, initializes inherited `rv7xx`/`evergreen`/`ni` state, parses ATOM PowerPlay data, loads dependency defaults, determines voltage-control mechanisms, and initializes PowerTune defaults.
- `si_dpm_enable()` performs the hardware bring-up path: voltage and MC setup, SMC firmware load, SMC table construction, CAC/DTE/TDP setup, SMC start, DPM enable, thermal setup, and current state publication.
- `si_dpm_disable()` reverses active hardware state: fan/thermal cleanup, ULV disable, CAC/power containment disable, spread spectrum off, SMC reset/stop, ARB reset, and current state reset to boot.
- `si_dpm_early_init()` begins at the end of the chunk and assigns `adev->powerplay.pp_funcs = &si_dpm_funcs`; the rest of the function is outside this chunk.

## Major Data And Tables

- Firmware declarations cover `tahiti`, `pitcairn`, `pitcairn_k`, `verde`, `verde_k`, `oland`, `oland_k`, `hainan`, `hainan_k`, and `banks_k_2` SMC images.
- `union power_info`, `union fan_info`, `union pplib_clock_info`, and `union pplib_power_state` provide overlay views of versioned ATOM/PPLIB structures.
- `r600_utc[]` and `r600_dtc[]` are default transition controller tables used by `si_program_tp()`.
- Large static `si_cac_config_reg` arrays encode ASIC-family-specific CAC weight/config/override registers for Tahiti, Pitcairn, Cape Verde/Verde variants, Oland/Mars variants, and Hainan.
- Static `si_powertune_data` tables provide default CAC windowing, leakage coefficients, DC CAC levels, LTA/LTS defaults, and enable flags.
- Static `si_dte_data` tables provide DTE filter, temperature, resistance, and thermal dependency defaults for ASIC and board variants.
- Runtime state is stored in `adev->pm.dpm.priv` as `struct si_power_info`, whose first fields embed inherited `ni_power_info`, `evergreen_power_info`, and `rv7xx_power_info` access paths.

## Initialization Control Flow

`si_dpm_sw_init()` registers thermal IRQ IDs 230 and 231, initializes default DPM policy values, optionally loads SMC firmware, initializes thermal work, then calls `si_dpm_init()`. Failure after `si_dpm_init()` calls `si_dpm_fini()`.

`si_dpm_init()`:

- Allocates `struct si_power_info` and binds it to `adev->pm.dpm.priv`.
- Captures PCIe generation support and boot PCIe generation.
- Reads max VDDC and leakage VDDC entries from ATOM BIOS, then patches voltage dependency tables that use leakage index sentinels.
- Gets platform capabilities and extended power table data, then parses the BIOS PowerPlay table with `si_parse_power_table()`.
- Creates a fixed display-clock-to-VDDC dependency table with four entries.
- Initializes response times, SCLK/MCLK strobe thresholds, voltage-control mode discovery, spread-spectrum flags, thermal support, AC timing, PCIe performance request support, SMC SRAM size, dynamic clock/voltage constraints, PowerTune defaults, and fan mode baseline.

`si_parse_power_table()` maps ATOM PowerPlay state arrays into `adev->pm.dpm.ps`. For each state it allocates an SI-private `struct si_ps`, parses non-clock classification/capability data, and parses up to `SISLANDS_MAX_HARDWARE_POWERLEVELS` clock entries. It also fills VCE state SCLK/MCLK values from the referenced clock table.

`si_dpm_hw_init()` is the hardware activation wrapper. Under `adev->pm.mutex`, it calls `si_dpm_setup_asic()`, then `si_dpm_enable()`, updates `adev->pm.dpm_enabled`, and recomputes clocks through `amdgpu_legacy_dpm_compute_clocks()`.

## SMC Bring-Up And State Programming

`si_dpm_enable()` is the main sequencing function:

- Validates the SMC is not already running.
- Enables voltage control when GPIO or SVI2 voltage control is available.
- Builds voltage tables, initializes dynamic AC memory controller tables, spread spectrum, thermal protection, BSP/GIT/TP/TPP/SSTP/display-gap/voltage-controller registers.
- Uploads SMC firmware, reads the SMC firmware header, switches ARB timing from F0 to F1, builds the main SMC state table, initializes the SPLL table, ARB table index, MC register table, CAC tables, CAC hardware manager, DTE tables, and TDP limits.
- Programs response/deep-sleep registers, starts SMC execution, informs SMC about display state, enables SCLK control and global DPM, enables thermal auto-throttle, starts the thermal controller, and publishes the boot power state as current.

`si_process_firmware_header()` reads SMC SRAM offsets for the state table, soft registers, MC register table, fan table, ARB table, CAC table, DTE table, SPLL table, and PAPM table. Many later copy/write helpers depend on these offsets being valid.

`si_init_smc_table()` writes voltage masks and initial/ACPI/driver/ULV states into `si_pi->smc_statetable`, configures thermal and system flags, programs ULV MC timing if available, and copies the whole table to SMC SRAM.

`si_upload_sw_state()` clears the driver-state portion of the local SMC table, converts the requested power state into SMC format, and copies only the active driver state to SMC SRAM. `struct_size()` is used to bound the variable level array by the requested state's level count.

`si_set_power_state()` executes a runtime transition by disabling ULV, restricting enabled levels, optionally negotiating PCIe speed, ordering UVD/VCE clock changes, disabling CAC and power containment, halting SMC, uploading the new SW state/soft data/ULV state/MC tables/timing, updating PCIe lane width, resuming SMC, switching to SW state, enabling media clocks, re-enabling ULV/CAC/power containment, and refreshing power-control TDP levels.

## Power State Adjustment And Conversion

`si_apply_state_adjust_rules()` mutates the requested `struct si_ps` before upload. It applies ASIC-specific SCLK/MCLK caps, display-driven MCLK/SCLK switching restrictions, UVD and VCE constraints, AC/DC max limits, voltage dependency table limits, MCLK/SCLK ratio and delta rules, VDDC/VDDCI delta rules, and DC compatibility tagging.

`si_convert_power_state_to_smc()` converts adjusted performance levels into `SISLANDS_SMC_SWSTATE` levels. It sets UVD/DC flags, deep-sleep flags, per-level SCLK/MCLK/voltage/PCIe/MC flags, display watermarks, AC timing indexes, soft watermark threshold, BSP values, PowerTune containment fields, SQ ramping fields, and transition thresholds.

`si_convert_power_level_to_smc()` is the per-level converter. It calculates SCLK PLL fields, MCLK PLL fields, GDDR5 strobe/EDC/stutter flags, VDDC/VDDCI/MVDD values, standard CAC voltage, optional phase shedding value, maximum CU, and PCIe generation override.

Clock helpers include `si_calculate_sclk_params()`, `si_populate_sclk_value()`, `si_populate_mclk_value()`, `si_get_strobe_mode_settings()`, and memory clock ratio helpers for DDR3/GDDR5.

Voltage helpers include ATOM GPIO LUT and SVI2 table construction, trimming to SMC step limits, VDDC/VDDCI/MVDD mask population, phase shedding validation, voltage lookup by value, standard CAC voltage translation, and leakage-index patching.

## PowerTune, CAC, DTE, And TDP Handling

`si_initialize_powertune_defaults()` selects CAC, LCAC, override, PowerTune, and DTE tables based on ASIC type, PCI device, and revision. It enables power containment, CAC, SQ ramping, and DTE only when the selected defaults allow them. Some board variants adjust DTE tables from PL2 limits via `si_update_dte_from_pl2()`.

`si_initialize_smc_cac_tables()` configures `CG_CAC_CTRL`, derives dynamic CAC data, computes leakage LUTs either with temperature-dependent DTE leakage or simplified fixed-KT leakage, fills `PP_SIslands_CacConfig`, copies it to SMC SRAM, and writes `ticks_per_us` to a soft register. On failure it disables CAC and power containment.

`si_initialize_hardware_cac_manager()` writes LCAC, override, and weight register sequences to either direct MMIO or SMC CG-indirect address space.

`si_enable_smc_cac()` sends SMC messages to enable/disable CAC, CAC long-term average, and DTE. It skips enable when UVD PowerTune should be disabled for the requested state.

`si_populate_smc_tdp_limits()` calculates adjusted TDP and near-TDP limits, handles a Radeon 430/520 workaround, writes TDP fields to the SMC table, and optionally writes PAPM parameters when platform power management is enabled. `si_populate_smc_tdp_limits_2()` writes the near/safe limit pair later.

`si_enable_power_containment()` toggles SMC TDP clamping active/inactive messages.

## Memory Controller And Timing Flow

Memory ARB helpers copy and switch F0-F3 timing register sets, initialize the SMC ARB table index, force ARB back to F0 on shutdown, and calculate refresh rate from MC row configuration and engine clock.

`si_initialize_mc_reg_table()` reads low-power MC register defaults, pulls the VBIOS MC register table for the current memory module, copies and expands special register cases, maps S1 addresses to low-power S0 aliases, and computes a `valid_flag` bitmask for registers whose data changes across timing entries.

`si_populate_mc_reg_table()` creates the SMC MC register table with address slots and data for initial, ACPI, ULV, and driver-state entries, then copies it to SMC SRAM. `si_upload_mc_reg_table()` updates only the driver-state MC register sets for a requested state.

`si_program_memory_timing_parameters()` and its lower-level helpers ask ATOM BIOS to program engine/DRAM timing for each performance level, then copy the resulting ARB timing register set into SMC SRAM.

## Fan, Thermal, And Interrupt Flow

Thermal control uses SI thermal registers and SMC messages:

- `si_thermal_set_temperature_range()` writes low/high interrupt thresholds and DPM thermal threshold, storing min/max in `adev->pm.dpm.thermal`.
- `si_thermal_enable_alert()` masks/unmasks thermal interrupt bits and sends `PPSMC_MSG_EnableThermalInterrupt` when enabling.
- `si_thermal_start_thermal_controller()` initializes tach/PWM response settings, sets range, enables alerts, optionally halts SMC to upload a fan table, resumes SMC, and starts SMC fan control.
- `si_thermal_stop_thermal_controller()` restores default fan mode and stops SMC fan control.

Fan APIs in this chunk expose PWM get/set and fan-control mode get/set. Manual PWM mode refuses to operate while the SMC owns the fan. Automatic mode either restarts SMC fan control or restores the default hardware fan mode.

Thermal IRQ processing recognizes legacy source IDs 230 and 231, sets `thermal.high_to_low`, and schedules `adev->pm.dpm.thermal.work`. The actual work handler is external.

## PCIe, UVD, VCE, ULV, And Display Interactions

PCIe helpers compute maximum requested generation across power levels, read current link speed, request higher speed before state change through ACPI when supported, notify lower speed after state change, and update SMC non-ULV lane width when requested lane count changes.

UVD clock helpers set UVD clocks before or after engine-clock changes depending on whether SCLK is moving down or up. `si_should_disable_uvd_powertune()` suppresses CAC/TDP clamping for UVD states when the dynamic flag requests it.

VCE handling derives required voltage from the VCE dependency table, raises SCLK/MCLK/VDDC minimums for active VCE states, and gates/ungates the VCE IP block while programming VCE clocks during state changes.

ULV helpers create and upload the ULV SMC state when BIOS data has a ULV state, check compatibility against the requested low MCLK, display voltage needs, and active UVD clocks, and enable/disable ULV through SMC messages.

Display handling influences MCLK switching through vblank timing, number of displays, high pixel clock counts, display clock voltage dependencies, display gap programming, SMC display-present messages, and MCLK change blocking soft registers.

## State Mutations And Persistent Fields

Important mutated fields include:

- `adev->pm.dpm.priv`, `ps`, `num_ps`, `boot_ps`, `uvd_ps`, `current_ps`, `requested_ps`, `dpm_enabled`, `forced_level`, dynamic dependency tables, VCE state clocks, fan data, and thermal thresholds.
- `si_pi` SMC offsets, `smc_statetable`, `smc_mc_reg_table`, `mc_reg_table`, voltage tables, leakage voltage table, PowerTune/DTE dynamic fields, ULV parameters, PCIe forcing state, fan default state, and `max_cu`.
- Embedded `ni_pi` flags for power containment, CAC, CAC long-term average, SQ ramping, CAC enabled state, and CAC configuration requirements.
- Embedded `eg_pi` current/requested copies, ACPI VDDCI, UVD enabled state, dynamic AC timing, deep sleep, EDC threshold, and PCIe performance request support.
- Embedded `rv7xx` flags for voltage/MVDD control, spread spectrum, thermal protection, BSP/PSP values, ACPI VDDC, min/max VDDC, and active throttle sources.

Most hardware state changes are direct MMIO writes, SMC soft-register writes, or SMC SRAM copies. Many values are converted to big-endian before being copied to SMC-owned tables.

## Dependencies

This chunk depends heavily on:

- AMDGPU core device, PM, DPM, IRQ, firmware, and IP block infrastructure from `amdgpu.h`, `amdgpu_pm.h`, `amdgpu_dpm.h`, `amdgpu_dpm_internal.h`, and `legacy_dpm.h`.
- ATOM BIOS helpers for PowerPlay parsing, voltage tables, leakage voltage, spread spectrum, PLL dividers, memory timings, platform capabilities, and extended power tables.
- SI SMC helpers such as `amdgpu_si_send_msg_to_smc()`, `amdgpu_si_copy_bytes_to_smc()`, `amdgpu_si_read_smc_sram_dword()`, `amdgpu_si_write_smc_sram_dword()`, `amdgpu_si_load_smc_ucode()`, `amdgpu_si_start_smc()`, `amdgpu_si_reset_smc()`, and SMC clock/jump utilities.
- Register definitions and masks from SI-era BIF, DCE, GCA, GMC, and SMU headers.
- Kernel facilities: firmware loading, workqueues, mutexes, debugfs `seq_file`, endian conversion, fixed-point math, allocation helpers/macros, ACPI PCIe performance requests when configured, and DRM logging.

## Risks And Edge Cases

- Many routines assume BIOS tables are valid and ordered. Some validate counts, but several table dereferences depend on nonzero counts established elsewhere.
- Failure paths in initialization can leak partially allocated `ps_priv` entries when `si_parse_power_table()` fails after allocating some states, because cleanup is only called by higher layers in some paths.
- `si_dpm_fini()` frees `adev->pm.dpm.priv` before freeing `vddc_dependency_on_dispclk.entries`; the dependency table is outside `priv`, so this is not directly invalid, but the order is easy to misread during maintenance.
- `si_calculate_adjusted_tdp_limits()` checks unsigned `*tdp_limit <= 0` and `*near_tdp_limit <= 0`; this works as zero checks but looks like signed validation.
- Some fallback behavior disables features silently or after logging, such as CAC/power containment, SQ ramping, phase shedding, dynamic AC timing, and SMC fan control.
- Direct hardware sequencing is fragile: SMC halt/resume boundaries protect several table writes, and changing ordering around CAC, TDP, MC timing, or UVD/VCE clocks can cause hangs or flicker.
- Display workaround logic is intentionally ad hoc for SI, especially high-pixel-clock and multi-display MCLK/SCLK restrictions.
- Several disabled `#if 0` blocks show abandoned or pending functionality for thermal state notification, ULP transitions, reset, deep sleep requests, and RPM fan control.
- `si_dpm_get_fan_control_mode()` returns `0` without writing `*fan_mode` when SMC controls the fan, which callers must interpret carefully.
- `si_get_vce_clock_voltage()` sets the highest table voltage when no match exists but still returns `-EINVAL`, so callers that only inspect the voltage may behave differently from callers that treat the return value as fatal.

## Unresolved Cross-Chunk References

- `si_dpm_funcs` is forward-declared and assigned in `si_dpm_early_init()`, but its definition is beyond line 7997.
- `si_dpm_ip_funcs`, `si_dpm_irq_funcs`, and `si_dpm_set_irq_funcs()` are referenced or forward-declared in this chunk but their definitions/uses are outside this line range.
- The remainder of `si_dpm_early_init()` is outside the chunk; this chunk only shows assignment of `adev->powerplay.pp_funcs`.
- Public registration of the IP block and final wiring of callbacks to the AMDGPU driver are outside this chunk.
- SMC helper implementations, ATOM BIOS parser implementations, thermal work handler implementation, and most structure definitions live in other files/headers.
