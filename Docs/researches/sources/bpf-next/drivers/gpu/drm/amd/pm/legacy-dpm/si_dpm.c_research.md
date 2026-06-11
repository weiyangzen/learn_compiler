# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.c/chunk-d873685ccd9b-00001-of-00002_research.md` |
| 2 | 262144-266855 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.c/chunk-d873685ccd9b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d873685ccd9b-00001-of-00002`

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

### Chunk 2: `chunk-d873685ccd9b-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.c`

Partial view of the Southern Islands legacy DPM implementation, focused on registration of power-management callbacks, power-state equality, sensor reads, and thermal IRQ wiring.

Purpose:
This chunk exposes the integration surface between SI DPM and the AMDGPU power-management/IP block framework. It assigns DPM operations through `amd_pm_funcs`, exposes an SMC IP block descriptor, provides runtime sensor reads for clocks/temperature, and registers thermal interrupt handlers.

Important symbols/configuration:
- `si_are_power_levels_equal(...)`: compares two `rv7xx_pl` performance levels by `mclk`, `sclk`, `pcie_gen`, `vddc`, and `vddci`.
- `si_check_state_equal(...)`: compares requested/current `amdgpu_ps` states via SI-specific `si_ps` performance levels, then uses UVD-related clocks `vclk`, `dclk`, `evclk`, and `ecclk` as tie-breakers.
- `si_dpm_read_sensor(...)`: handles:
  - `AMDGPU_PP_SENSOR_GFX_SCLK`
  - `AMDGPU_PP_SENSOR_GFX_MCLK`
  - `AMDGPU_PP_SENSOR_GPU_TEMP`
- `si_dpm_ip_funcs`: AMD IP lifecycle callbacks for DPM: init/fini, suspend/resume, idle checks, clockgating, powergating.
- `si_smu_ip_block`: declares this block as `AMD_IP_BLOCK_TYPE_SMC`, version `6.0.0`.
- `si_dpm_funcs`: legacy power-management function table, including power-state transitions, clock queries, fan control, VCE clock-state lookup, sensor reads, and clock computation.
- `si_dpm_irq_funcs` / `si_dpm_set_irq_funcs(...)`: bind thermal IRQ `set` and `process` handlers.

Dependencies:
- AMDGPU core types: `struct amdgpu_device`, `struct amdgpu_ps`, `struct amdgpu_ip_block_version`.
- Legacy DPM types/helpers: `struct evergreen_power_info`, `evergreen_get_pi`, `struct si_ps`, `si_get_ps`.
- Register access and SI register definitions: `RREG32(mmTARGET_AND_CURRENT_PROFILE_INDEX)` and `TARGET_AND_CURRENT_PROFILE_INDEX` masks/shifts.
- Error conventions: `-EINVAL`, `-EOPNOTSUPP`.
- External callbacks referenced but not defined in this chunk, such as `si_dpm_hw_init`, `si_dpm_get_temp`, `si_dpm_set_power_state`, fan-control functions, and interrupt handlers.

Integration role:
This code is mostly glue between the hardware-specific SI DPM implementation and generic AMDGPU PM/IP frameworks. `si_dpm_funcs` is the main PM vtable used by higher-level powerplay/legacy DPM code, while `si_dpm_ip_funcs` lets the SI DPM block participate in the driver IP lifecycle. Sensor reads map current hardware profile index state into values from the current runtime power state.

Risks:
- `si_check_state_equal` validates `si_cps` but does not explicitly check `si_rps` before dereferencing it.
- `si_dpm_read_sensor` assumes `size` is non-null before `*size < 4`; this chunk does not show caller guarantees.
- `si_dpm_read_sensor` assumes `ps` is valid after `si_get_ps(rps)`; no null check is visible.
- Sensor clock values are taken from the current runtime power-state table using the hardware current profile index; invalid or stale state tables could produce errors or incorrect readings.
- `printk("si_cps is NULL\n")` is a raw kernel log call without rate limiting or device context in this visible code.

Study notes:
- The SI DPM layer models each power state as multiple performance levels, and equality is strict across clocks, PCIe generation, and voltages.
- UVD/video clocks are not part of `rv7xx_pl`, so `si_check_state_equal` checks them separately after performance levels match.
- The current performance level is read from `mmTARGET_AND_CURRENT_PROFILE_INDEX`, then used as an index into `ps->performance_levels`.
- This chunk is callback-heavy; understanding runtime behavior requires following the function pointers registered in `si_dpm_funcs` and `si_dpm_ip_funcs`.
