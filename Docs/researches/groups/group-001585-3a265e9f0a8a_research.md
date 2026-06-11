## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pppcielanes.c`
- Purpose: tiny translation unit for PCIe lane-width encoding/decoding used by PowerPlay code when BIOS/SMC tables store compact lane codes instead of literal lane counts.
- Important symbols: `pp_r600_encode_lanes[]` maps literal lane counts 0..16 to encoded bit values; `pp_r600_decoded_lanes[]` maps small encoded values back to widths; exported helpers are `encode_pcie_lane_width()` and `decode_pcie_lane_width()`.
- Dependencies: only `linux/types.h` plus AtomBIOS-related headers and its own header; no dynamic state or hardware I/O.
- Integration role: utility layer for other hwmgr code that needs to convert between software-visible PCIe widths and firmware table encodings.
- Risks: neither function validates indices, so callers must guarantee table/range correctness. The decode table is sparse and index `0` returns `16`, which is non-obvious and worth tracing against firmware conventions before reuse.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pppcielanes.h`
- Purpose: public interface for the PCIe lane encode/decode helpers.
- Important symbols: `encode_pcie_lane_width(uint32_t)` and `decode_pcie_lane_width(uint32_t)`.
- Dependencies: expects fixed-width integer types through transitive includes; uses a simple include guard `PP_PCIELANES_H`.
- Integration role: lets other PowerPlay modules stay agnostic of the lookup-table implementation in `pppcielanes.c`.
- Risks/study notes: no contract is documented for valid inputs; safe use depends on callers already knowing the firmware encoding domain.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pptable_v1_0.h`
- Purpose: packed ABI definition for Tonga/Fiji/Polaris PowerPlay table v1.0 layouts as read from VBIOS/AtomBIOS.
- Important symbols/config:
  - Capability and classification bit macros such as `ATOM_TONGA_PP_PLATFORM_CAP_*`, `ATOM_PPLIB_CLASSIFICATION_*`, `ATOM_Tonga_TABLE_REVISION_TONGA`.
  - Core top-level table `ATOM_Tonga_POWERPLAYTABLE` with offsets to all subtables.
  - Packed subtable structs for state arrays, SCLK/MCLK dependencies, PCIe tables, MM dependencies, voltage lookup tables, fan/thermal controller tables, PowerTune/PPM/hard-limit/GPIO tables.
  - Revision-polymorphic variants: Tonga vs Fiji vs Polaris fan and PowerTune tables, Tonga vs Polaris SCLK/PCIe tables.
- Dependencies: `#pragma pack(push, 1)` and `hwmgr.h`; this is binary-layout-critical and tightly coupled to little-endian field decoding in parser code.
- Integration role: canonical schema consumed by `process_pptables_v1_0.c`; offsets and `ucRevId` gates drive parser branching for ASIC-family differences.
- Risks: raw offset-based parsing means any structure drift or wrong revision interpretation is fatal. Several names/types reflect firmware history rather than C clarity (`usPCIELaneWidth` is `UCHAR`, many reserved fields), so consumers must trust layout over naming.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/process_pptables_v1_0.c`
- Purpose: parser/initializer for newer PowerPlay table format (`pptable_v1_0`) used by Tonga/Fiji/Polaris-era hwmgr code.
- Important symbols:
  - Lifecycle: `pp_tables_v1_0_initialize()`, `pp_tables_v1_0_uninitialize()`, exported via `pptable_v1_0_funcs`.
  - BIOS access: `get_powerplay_table()` caches `PowerPlayInfo` from AtomBIOS in `hwmgr->soft_pp_table`.
  - Table translators: `get_vddc_lookup_table()`, `get_*_dependency_table()`, `get_pcie_table()`, `get_cac_tdp_table()`, `get_gpio_table()`, `get_hard_limits()`.
  - State/VCE accessors: `get_number_of_powerplay_table_entries_v1_0()`, `get_powerplay_table_entry_v1_0()`, `ppt_get_vce_state_table_entry_v1_0()`.
- Dependencies: `pp_debug.h` assertions, `linux/slab.h` allocators, AtomBIOS helpers, many `phm_*` software table types from `hwmgr.h` and related headers.
- Integration role: converts packed firmware tables into heap-backed `phm_ppt_v1_information` structures and populates `hwmgr->platform_descriptor`, `hwmgr->thermal_controller`, `hwmgr->dyn_state`, and VCE state caches for backend-specific code.
- Risks:
  - Heavy reliance on unchecked offset arithmetic into the BIOS blob; guards mostly validate nonzero entry counts, not full bounds against `soft_pp_table_size`.
  - Revision-based type punning (`ucRevId < 1`, `< 3`, `< 4`, `>= 9`) is central; any undocumented firmware variant can misparse silently.
  - A few conversions look suspicious, e.g. `le16_to_cpu()` applied to 8-bit fan fields and `get_gpio_table()` asserting but not failing hard.
- Study notes: read this together with `pptable_v1_0.h`; the parser is mostly a field-by-field ABI decoder plus capability plumbing.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/process_pptables_v1_0.h`
- Purpose: exported API for the v1.0 PowerPlay-table parser.
- Important symbols: `pptable_v1_0_funcs`, `get_number_of_powerplay_table_entries_v1_0()`, `get_powerplay_table_entry_v1_0()`.
- Dependencies: `hwmgr.h` for `struct pp_hwmgr`, `pp_power_state`, and `pp_table_func`.
- Integration role: backend hwmgr implementations can bind this parser through `hwmgr->pptable_func`.
- Risks/study notes: callback signature in `get_powerplay_table_entry_v1_0()` shows the parser delegates hardware-state interpretation to ASIC-specific code rather than owning that logic.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/processpptables.c`
- Purpose: legacy/general PowerPlay-table parser for older `ATOM_PPLIB_POWERPLAYTABLE*` formats, including extended-header tables for multimedia clocks, CAC/TDP, and DPM dependencies.
- Important symbols/config:
  - Numerous offset helpers (`get_vce_*`, `get_uvd_*`, `get_samu_*`, `get_acp_*`, `get_cacp_tdp_table_offset()`, `get_sclk_vdd_gfx_table_offset()`).
  - `soft_dummy_pp_table[]`: baked-in fallback PP table for `CHIP_RAVEN`.
  - Lifecycle via `pptable_funcs` with `pp_tables_initialize()` / `pp_tables_uninitialize()`.
  - State readers: `pp_tables_get_num_of_entries()`, `pp_tables_get_entry()`, VCE state helpers.
  - Table translators for generic clock/voltage dependency tables, UVD/VCE/SAMU/ACP tables, CAC leakage, phase shedding, PPM, overdrive limits.
- Dependencies: AtomBIOS structures from `pptable.h`/`atombios.h`, Linux allocation helpers, DRM/AMDGPU types, `hwmgr.h`, `hardwaremanager.h`.
- Integration role: central bridge from old VBIOS PP tables to `hwmgr->dyn_state`, thermal config, overdrive limits, and state enumeration used by many older ASIC backends; `smu10_hwmgr.c` still binds to this parser.
- Risks:
  - Same raw offset arithmetic pattern as the v1.0 parser, with minimal size/bounds checking.
  - Parser behavior depends on `usTableSize` and extended-header version constants; wrong firmware sizes cause skipped features rather than explicit failure.
  - The Raven dummy table is a hardcoded binary blob, so debugging Raven bring-up requires understanding this synthetic path, not just actual VBIOS contents.
- Study notes: this file is the compatibility parser; compare with `process_pptables_v1_0.c` to see AMD’s shift from mixed legacy tables to more explicit per-subtable schemas.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/processpptables.h`
- Purpose: interface for the legacy/general PP-table parser.
- Important symbols: `pptable_funcs`, `pp_tables_hw_clock_info_callback`, `pp_tables_get_num_of_entries()`, `pp_tables_get_entry()`, `pp_tables_get_response_times()`.
- Dependencies: forward declarations only; keeps compile coupling low.
- Integration role: backends like `smu10_hwmgr.c` call through this API to obtain abstract `pp_power_state` objects from VBIOS tables.
- Study notes: callback-based design makes the parser generic across ASIC families with different hardware-state payloads.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_hwmgr.c`
- Purpose: Raven/SMU10 hardware manager implementation, wiring runtime DPM, sensor reads, power gating, fine-grain clock control, and PP-table integration into a `pp_hwmgr_func` vtable.
- Important symbols/config:
  - Entry point: `smu10_init_function_pointers()` binds `smu10_hwmgr_funcs` and legacy `pptable_funcs`.
  - Backend setup: `smu10_hwmgr_backend_init()` allocates `struct smu10_hwmgr`, populates clock tables from SMU (`smu10_populate_clock_table()`), seeds default platform caps/state.
  - SMU message wrappers: display/fabric/gfx clock setters, power profile selection, GFXOFF toggles, watermark upload, ASIC reset.
  - DPM/user-facing controls: `smu10_dpm_force_dpm_level()`, `smu10_force_clock_level()`, `smu10_emit_clock_levels()`, `smu10_set_fine_grain_clk_vol()`.
  - Sensors: `smu10_read_sensor()` plus thermal decode in `smu10_thermal_get_temperature()`.
- Dependencies: extensive SMU/ASIC register and firmware messaging stack (`smum_send_msg_*`, SMU table manager, SOC15 register macros), `processpptables.h`, `smu10_hwmgr.h`, `rv_ppsmc.h`, `soc15_common.h`.
- Integration role: consumes PP-table metadata for state enumeration, but largely uses live SMU tables/messages for clock-voltage policy; this is the runtime control plane for Raven-class APUs.
- Risks:
  - Many functions are stubs returning `0` (`construct_max_power_limits_table`, `construct_boot_state`, `apply_state_adjust_rules`, etc.), so behavior is intentionally partial.
  - Error unwinding in backend init is thin; failures after allocation can leak partially initialized state.
  - Units vary constantly: MHz, 10 KHz, KHz, and raw SMU message units all coexist. The code often converts by `/100`, `*100`, or `*10`; this is easy to misuse.
  - Several paths assume non-null dependency tables (`vdd_dep_on_fclk`, etc.) after population.
- Study notes: understand this file as an SMU message orchestrator first and a PP-table consumer second.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_hwmgr.h`
- Purpose: data-model header for the SMU10 Raven backend.
- Important symbols:
  - Core backend structs: `smu10_power_level`, `smu10_uvd_clocks`, `smu10_power_state`, `smu10_voltage_dependency_table`, `smu10_clock_voltage_information`, `smu10_hwmgr`.
  - Constants for hardware power levels, scoreboard bits, UMD pstate target clocks, and DPM flags.
  - Helper enums/bitfields such as `enum smu10_pstate_previous_action` and `struct pp_disable_nbpslo_flags`.
- Dependencies: `hwmgr.h`, `smu10_inc.h`, `smu10_driver_if.h`, `rv_ppsmc.h`.
- Integration role: shared contract between `smu10_hwmgr.c` and the rest of the powerplay framework; encodes both software state and SMU-facing table content.
- Risks/study notes: many fields represent cached firmware state and driver policy simultaneously; the distinction matters when tracing bugs involving resume, manual overdrive, or display clock constraints.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`
- Purpose: small include aggregator for SMU10-specific register definition headers.
- Important symbols: imports MP, NBIO, and THM default/offset/sh_mask headers; defines `ixDDI_PHY_GEN_STATUS`.
- Dependencies: generated ASIC register headers under `asic_reg/...`.
- Integration role: centralizes low-level register constants used by SMU10 backend code.
- Study notes: no logic here; its value is ABI/register naming consistency.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_baco.c`
- Purpose: BACO support helpers for SMU7-era ASICs.
- Important symbols:
  - `smu7_get_bamaco_support()` checks platform cap `PHM_PlatformCaps_BACO` and a BIF fuse strap to decide support.
  - `smu7_baco_get_state()` reads `mmBACO_CNTL` to report `BACO_STATE_IN/OUT`.
  - `smu7_baco_set_state()` dispatches to ASIC-specific implementations (`tonga_baco_set_state`, `fiji_baco_set_state`, `polaris_baco_set_state`, optionally `ci_baco_set_state`).
- Dependencies: ASIC-specific BACO modules, SMU/BIF register headers, `amdgpu.h`, `hwmgr.h`.
- Integration role: thin feature shim that hides per-ASIC BACO entry/exit details from higher-level power management code.
- Risks/study notes: support is capability- and ASIC-gated; unsupported chips return `-EINVAL`, so callers need fallback behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_baco.h`
- Purpose: header for the SMU7 BACO helpers.
- Important symbols: declarations for `smu7_get_bamaco_support()`, `smu7_baco_get_state()`, `smu7_baco_set_state()`.
- Dependencies: `hwmgr.h`, `common_baco.h`.
- Integration role: exposes BACO control to other SMU7/Tonga/Fiji/Polaris power-management code.
- Study notes: function name `get_bamaco_support` appears to preserve an existing typo/API spelling.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_clockpowergating.c`
- Purpose: SMU7 clock/power-gating control for multimedia blocks and selected graphics/system sub-blocks.
- Important symbols:
  - Media gating: `smu7_powergate_uvd()`, `smu7_powergate_vce()`, `smu7_disable_clock_power_gating()`, plus internal UVD/VCE DPM enable/disable and power up/down helpers.
  - Clock-gating dispatcher: `smu7_update_clock_gatings()` maps packed `msg_id` bitfields to SMU messages and clock-gating masks for GFX/BIF/MC/DRM/HDP/SDMA/ROM blocks.
  - `smu7_powergate_gfx()` controls per-CU graphics power gating.
- Dependencies: `smu7_hwmgr.h`, `smu7_common.h`, `smum_send_msg_*`, and AMD IP block power/clock-gating calls on `amdgpu_device`.
- Integration role: runtime control layer between powerplay policy and SMU firmware for power/clock state of UVD/VCE/GFX and misc system blocks.
- Risks:
  - The `msg_id` encoding contract is implicit and external; if producers encode group/block/state bits incorrectly, the function returns `-EINVAL` or toggles the wrong feature.
  - UVD/VCE gating combines SMU table updates, SMU messages, and DRM IP-gating calls; ordering matters for safe bring-up/shutdown.
- Study notes: this file is mostly message selection logic; trace the macros in the headers to understand what each packed state bit enables.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_clockpowergating.h`
- Purpose: public declarations for SMU7 clock/power-gating routines.
- Important symbols: `smu7_powergate_vce()`, `smu7_powergate_uvd()`, `smu7_powergate_acp()`, `smu7_disable_clock_power_gating()`, `smu7_update_clock_gatings()`, `smu7_powergate_gfx()`.
- Dependencies: `smu7_hwmgr.h`.
- Integration role: lets other SMU7 backend components invoke gating services without depending on implementation details.
- Risks/study notes: `smu7_powergate_acp()` is declared here but not visible in the provided implementation subset, so its definition must live elsewhere.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_dyn_defaults.h`
- Purpose: compile-time default constants for SMU7 dynamic power-management tuning.
- Important symbols/config: default register/threshold values such as `SMU7_VOTINGRIGHTSCLIENTS_DFLT*`, `SMU7_THERMALPROTECTCOUNTER_DFLT`, `SMU7_REFERENCEDIVIDER_DFLT`, `SMU7_TARGETACTIVITY_DFLT`, `SMU7_MCLK_TARGETACTIVITY_DFLT`, `SMU7_SCLK_TARGETACTIVITY_DFLT`.
- Dependencies: none beyond inclusion.
- Integration role: parameter bank for SMU7 setup code elsewhere; centralizes magic-number defaults instead of scattering them through implementation files.
- Risks/study notes: values are opaque hardware tuning constants. Any change is effectively firmware-policy work, not ordinary refactoring.
