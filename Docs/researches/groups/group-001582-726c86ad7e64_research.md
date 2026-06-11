## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/kv_dpm.c`
- Purpose: Kaveri/Kabini/Mullins legacy DPM implementation for AMDGPU. It builds SMU7 fusion DPM tables from AtomBIOS and runtime dependency tables, programs SMU/MMIO registers, manages per-block DPM/powergating, and exposes the backend through `amd_pm_funcs` and `amd_ip_funcs`.
- Important symbols/configuration: `kv_dpm_enable()` is the bring-up sequence; `kv_dpm_set_power_state()` is the main runtime transition path; `kv_parse_sys_info_table()` and `kv_parse_power_table()` consume AtomBIOS data; `kv_init_graphics_levels()`, `kv_upload_dpm_settings()`, `kv_populate_{uvd,vce,samu,acp}_table()` materialize SMU tables; `kv_enable_didt()`, `kv_enable_smc_cac()`, `kv_enable_ulv()`, `kv_enable_nb_dpm()` toggle platform features; `kv_dpm_powergate_{uvd,vce,samu,acp}()` coordinate block gating with SMU messages. Static tables like `didt_config_kv[]` encode register programming recipes.
- Dependencies: heavy use of `amdgpu_device`, DPM dynamic-state tables parsed elsewhere, AtomBIOS helpers (`amdgpu_atombios_get_clock_dividers`, `amdgpu_atom_parse_data_header`), SMU helpers from `kv_smc.c`, register access macros from `cikd.h`/SMU/GFX headers, and generic legacy helpers from `legacy_dpm.c`.
- Integration role: this is the ASIC-specific backend that `kv_dpm_early_init()` installs into `adev->powerplay.pp_funcs`; the generic legacy DPM layer later calls its hooks for state selection, thermal reactions, debugfs reporting, and sensor reads.
- Risks: lots of raw register/SMC SRAM writes with limited validation; multiple hardcoded thresholds and comments marked `???`; duplicated logic for Kabini/Mullins versus other KV-class parts increases divergence risk; BIOS-derived table counts are trusted heavily; big-endian SMU table fields require consistent `cpu_to_be*`/`be*_to_cpu` usage; many optional features are controlled by booleans and silently no-op if unset.
- Study notes: trace `kv_dpm_init() -> kv_dpm_enable() -> kv_dpm_set_power_state()` first. The key data flow is AtomBIOS/extended tables into `kv_power_info`, then into `SMU7_Fusion_DpmTable` fields in SMU SRAM, then runtime mask/force messages sent to the SMU.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/kv_dpm.h`
- Purpose: private KV DPM header defining constants, per-platform mapping tables, power-state structures, and the `kv_power_info` scratch/state object used by `kv_dpm.c`.
- Important symbols/configuration: `SUMO_MAX_HARDWARE_POWERLEVELS`, `SUMO_MAX_NUMBER_VOLTAGES`, `KV_NUM_NBPSTATES`, `KV_TEMP_RANGE_{MIN,MAX}` constrain table sizes and thermal behavior; `kv_pl` and `kv_ps` model parsed/adjusted power states; `kv_sys_info` stores AtomBIOS-integrated system info; `kv_power_info` holds feature caps, SMU table images, boot/current/requested states, and gating state.
- Dependencies: includes `smu7_fusion.h` for SMU table layouts and `ppsmc.h` for message enums; depends on core AMDGPU types like `struct amdgpu_device` and `struct amdgpu_ps`.
- Integration role: shared contract between the high-level KV DPM logic and the low-level SMC transport helpers. It also publishes the `amdgpu_kv_*` helpers implemented in `kv_smc.c`.
- Risks: structure layout is central to correctness, especially arrays mirroring SMU table sizes; size mismatches against firmware expectations would be catastrophic. The header also bakes in several platform limits that must stay aligned with firmware and BIOS assumptions.
- Study notes: `kv_power_info` is the main object to understand; it ties together firmware offsets, runtime caps, table images, and current/requested policy state.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/kv_smc.c`
- Purpose: low-level KV SMU transport helpers for sending PPSMC messages and reading/writing SMC SRAM.
- Important symbols/configuration: `amdgpu_kv_notify_message_to_smu()` writes `mmSMC_MESSAGE_0` and polls `mmSMC_RESP_0`; `amdgpu_kv_send_msg_to_smc_with_parameter()` stages `mmSMC_MSG_ARG_0`; `kv_set_smc_sram_address()` validates alignment/range and sets indirect addressing; `amdgpu_kv_copy_bytes_to_smc()` performs endian-aware, partial-word-safe SRAM writes.
- Dependencies: register definitions from `cikd.h` and SMU headers; message IDs from `ppsmc.h`; timeout behavior depends on `adev->usec_timeout`.
- Integration role: all higher-level KV power-management code goes through these helpers when programming firmware-resident DPM tables or issuing state-change commands.
- Risks: response handling treats `0xFF` and `0xFE` as generic `-EINVAL` and otherwise accepts nonzero `tmp == 1` only; no explicit locking around shared SMC accesses; `amdgpu_kv_copy_bytes_to_smc()` is correctness-critical because SMU SRAM is treated as big-endian and requires read-modify-write for unaligned tails.
- Study notes: this file is the best place to understand the firmware ABI boundary. The message path is simple; the SRAM copy helper is the subtle part.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/legacy_dpm.c`
- Purpose: generic legacy DPM support layer shared by older ASIC backends. It parses PowerPlay/extended BIOS tables, installs thermal metadata, chooses target power states, and orchestrates state transitions through backend `pp_funcs`.
- Important symbols/configuration: `amdgpu_parse_extended_power_table()` populates dynamic dependency tables for SCLK/MCLK/VCE/UVD/SAMU/ACP/CAC/PPM data; `amdgpu_add_thermal_controller()` detects internal/external thermal control; `amdgpu_dpm_pick_power_state()` selects a policy state; `amdgpu_dpm_change_power_state_locked()` drives pre/set/post callbacks; `amdgpu_dpm_thermal_work_handler()` handles interrupt-driven thermal fallback.
- Dependencies: AtomBIOS table layouts and offsets are parsed directly from the BIOS blob; relies on backend-installed `adev->powerplay.pp_funcs`; uses I2C and display helpers for thermal controller discovery and display-based policy decisions.
- Integration role: this is the backend-agnostic coordinator. KV-specific code plugs into it by providing `amd_pm_funcs`, while this file supplies the common policy engine and BIOS-table parsing that fills `adev->pm.dpm.dyn_state`.
- Risks: extensive raw pointer arithmetic into variable-version BIOS tables; version/size gates are manual and easy to get wrong; many heap allocations occur during parsing and rely on later cleanup; thermal and policy transitions assume backends correctly implement the callback set.
- Study notes: read this before KV bring-up if you need the provenance of `adev->pm.dpm.dyn_state.*` tables. The main runtime control path is `amdgpu_legacy_dpm_compute_clocks() -> amdgpu_dpm_change_power_state_locked()`.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/legacy_dpm.h`
- Purpose: small public header for the generic legacy DPM helpers used by ASIC-specific backends.
- Important symbols/configuration: exposes debug print helpers, BIOS parsing/cleanup entry points, thermal controller setup, VCE-state lookup, clock recomputation, and the thermal work handler.
- Dependencies: assumes AMDGPU core types and workqueue types are already visible to includers.
- Integration role: `kv_dpm.c` includes this to reuse generic PowerPlay parsing and clock recomputation logic instead of duplicating it.
- Risks: minimal by itself; the main concern is that it exposes cross-file contracts without documenting ownership or sequencing.
- Study notes: useful as an index of generic services a legacy DPM backend is expected to call.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/ppsmc.h`
- Purpose: shared firmware-interface header defining PPSMC message IDs, flags, enums, and wire-width typedefs for legacy power-management SMU communication.
- Important symbols/configuration: `PPSMC_Msg`/`PPSMC_Result` types; message constants used throughout KV code such as `PPSMC_MSG_DPM_Enable`, `PPSMC_MSG_SCLKDPM_SetEnabledMask`, `PPSMC_MSG_UVDPowerON/OFF`, `PPSMC_MSG_EnableBAPM`, and KV/CI-specific extended IDs in the `0x12d+` range.
- Dependencies: none beyond integer typedefs already present in the kernel environment.
- Integration role: the numeric ABI between host driver code and SMU firmware. `kv_smc.c` and `kv_dpm.c` depend on these IDs being exact.
- Risks: duplicated macro definition for `PPSMC_MSG_PCIeDPM_Disable`; any mismatch with firmware message numbering breaks power management silently or catastrophically. `#pragma pack(push, 1)` suggests adjacent firmware-facing structures elsewhere depend on packed layout discipline.
- Study notes: treat this as ABI, not ordinary constants. When tracing behavior, map each backend action to its corresponding `PPSMC_MSG_*` value here.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/r600_dpm.h`
- Purpose: constant/enumeration header for older R600-family legacy DPM defaults and policy values.
- Important symbols/configuration: numerous default tuning constants (`R600_*_DFLT`), thermal limits, PWM modes, and enums for power levels, throttle direction, display watermark, and display gap policy.
- Dependencies: standalone macro/enum header.
- Integration role: in the provided subset it is only a shared definition file; no shown KV source includes or uses it directly.
- Risks: the large set of magic defaults has little local explanation, so misuse elsewhere would be hard to audit; thermal min/max are policy choices encoded as fixed macros.
- Study notes: relevant mainly for cross-generation comparison within `legacy-dpm`; it is not part of the KV-specific execution path shown here.
