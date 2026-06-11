## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.c`

This chunk implements most of the legacy Dynamic Power Management path for AMD Southern Islands GPUs in `amdgpu`: Tahiti, Pitcairn, Verde, Oland, and Hainan. It configures SMC firmware, PowerTune/CAC/DTE tables, voltage and clock state tables, memory timing tables, PCIe link behavior, fan/thermal control, and power-state transitions.

Important symbols and configuration include `si_dpm_funcs` integration, `MODULE_FIRMWARE()` declarations for SI SMC firmware blobs, `union power_info`, `union fan_info`, `union pplib_clock_info`, and many chip-specific static tables such as `cac_weights_*`, `lcac_*`, `powertune_data_*`, and `dte_data_*`. These constants are selected in `si_initialize_powertune_defaults()` based on `adev->asic_type`, PCI device ID, and revision.

The file depends heavily on AMDGPU core PM/DPM structures and AtomBIOS data: `amdgpu_device`, `amdgpu_ps`, `rv7xx_power_info`, `evergreen_power_info`, `ni_power_info`, `si_power_info`, Atom PowerPlay tables, voltage dependency tables, and SMC layout types such as `SISLANDS_SMC_STATETABLE`, `SISLANDS_SMC_SWSTATE`, `PP_SIslands_CacConfig`, and `SMC_SIslands_MCRegisters`. Hardware interaction is through register macros like `RREG32`, `WREG32`, `WREG32_P`, `RREG32_SMC`, `WREG32_SMC`, plus SMC helpers such as `amdgpu_si_copy_bytes_to_smc()`, `amdgpu_si_send_msg_to_smc()`, and SRAM read/write helpers.

Major implementation areas visible in this chunk:

- PowerTune/CAC/DTE: leakage calculation uses DRM fixed-point helpers and chip-specific coefficients. `si_initialize_smc_cac_tables()`, `si_initialize_hardware_cac_manager()`, and `si_initialize_smc_dte_tables()` build and upload SMC-side power containment data.
- State conversion: `si_convert_power_level_to_smc()` and `si_convert_power_state_to_smc()` translate driver power levels into big-endian SMC state structures, including SCLK/MPLL register images, voltage indexes, phase shedding, PCIe generation, memory flags, SQ ramping, and DPM2 containment values.
- Clock and voltage policy: `si_apply_state_adjust_rules()` clamps/normalizes power states based on display configuration, UVD/VCE activity, AC/DC limits, voltage dependency tables, high pixel-clock displays, and chip-specific caps.
- Memory timing: AtomBIOS MC register tables are imported, filtered by valid-changing registers, converted into SMC tables, and dynamically uploaded during state changes.
- SMC lifecycle: `si_upload_firmware()`, `si_process_firmware_header()`, `si_dpm_start_smc()`, `si_halt_smc()`, `si_resume_smc()`, and `si_dpm_stop_smc()` coordinate firmware loading and runtime control.
- Thermal/fan: thermal interrupt setup, temperature range programming, SMC fan-table upload, PWM read/write, and fan-control mode switching are implemented around `CG_THERMAL_*` and `CG_FDO_*` registers.
- Runtime integration: `si_dpm_sw_init()`, `si_dpm_hw_init()`, `si_dpm_suspend()`, `si_dpm_resume()`, `si_dpm_set_power_state()`, and debugfs/PM callbacks bind the implementation into the AMDGPU IP block lifecycle.

Risks and fragile areas:

- Many tables are hard-coded per ASIC/device ID, so wrong device matching can produce incorrect power, leakage, or thermal behavior.
- Several routines write raw hardware registers and SMC SRAM offsets; endian conversion and struct layout must match firmware ABI exactly.
- Array bounds are guarded in many places, but the code depends on BIOS-provided table counts and offsets being sane.
- Power-state changes require strict ordering: disable ULV/CAC/PowerTune, halt SMC, upload tables, program timings, resume SMC, switch state, then re-enable containment.
- Some paths degrade features silently on failure, for example disabling CAC, power containment, dynamic AC timing, or SMC fan control.
- The chunk contains disabled `#if 0` code and comments like `XXX`/`TODO`, indicating known incomplete validation around display requirements, deep sleep, reset behavior, and UVD powergating.

Study notes:

- Start with `si_dpm_init()` for data discovery and initial policy setup, then follow `si_dpm_enable()` for hardware/SMC bring-up order.
- For runtime state changes, trace `si_dpm_pre_set_power_state()` → `si_dpm_set_power_state()` → `si_dpm_post_set_power_state()`.
- For ABI-sensitive logic, focus on SMC upload functions and every `cpu_to_be*()` conversion.
- For display-related clock behavior, `si_apply_state_adjust_rules()` is the key policy function.
- For firmware selection, inspect `si_dpm_init_microcode()` device/revision mapping.
