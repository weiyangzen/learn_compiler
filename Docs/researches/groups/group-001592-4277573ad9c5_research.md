## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/hwmgr.h`
- Purpose: main PowerPlay hardware-manager contract. It defines the generic `pp_hwmgr` state object plus the function-table interfaces that ASIC-specific SMU/HWMGR backends implement.
- Important symbols: `pp_smumgr_func`, `pp_hwmgr_func`, and `pp_table_func` are the core dispatch vtables; `pp_hwmgr` stores runtime state such as SMU/backend pointers, PP tables, thermal/fan state, power states, DPM mode, overdrive/power-limit data, workload policy, and delayed work.
- Data model: the header also defines many shared PP table/dependency layouts (`phm_clock_voltage_dependency_table`, `phm_dynamic_state_info`, `phm_ppt_v1/v2/v3_information`, TDP/CAC/fan structs). Many use trailing flexible arrays, so `count` fields are part of the ABI contract.
- Dependencies: directly includes `amd_powerplay.h`, `hardwaremanager.h`, `hwmgr_ppt.h`, `ppatomctrl.h`, `power_state.h`, `smu_helper.h`, and Linux `seq_file.h`; most callback signatures rely on types from those headers.
- Integration role: generic PM flow calls `hwmgr_early_init/sw_init/hw_init/...` and then uses the function tables for backend-specific behavior; ASIC entry points like `smu7_init_function_pointers`, `smu8_init_function_pointers`, `vega12_hwmgr_init`, `vega20_hwmgr_init` bind those tables.
- Risks: very large interface surface means callback omissions or signature drift are easy to introduce; many `void *` fields weaken type safety; several near-duplicate dependency-table structs can cause confusion; count/type mismatches on flexible-array payloads would corrupt firmware tables; the `workload_prority` typo is a stable field name and cannot be “fixed” casually.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/polaris10_pwrvirus.h`
- Purpose: embeds a Polaris10 “power virus” workload as static command streams and DFY sections for low-level GPU/CP programming, likely used for stress/power validation paths rather than normal PM policy.
- Important symbols: `PWR_Command_Table` maps register writes as `{ data, reg }`; `PWR_DFY_Section` packages DFY control/address/size plus inline payload; `pwr_virus_table_pre`, `pwr_virus_section1`..`section6`, and `pwr_virus_table_post` define the whole sequence.
- Configuration content: the file hardcodes MEC microcode writes (`mmCP_HYP_MEC{1,2}_UCODE_*`), CP/HQD/MQD setup, DFY memory images at fixed GPU addresses, and large opaque instruction/data blobs. `dfy_size` values are part of the loader contract.
- Dependencies: depends on external register-name macros like `mmRLC_CNTL`, `mmCP_MEC_CNTL`, `mmCP_HQD_*`, `mmSRBM_GFX_CNTL`; those are not defined here, so inclusion order matters.
- Integration role: this is effectively binary tooling content expressed in C source. Callers can iterate the pre/post tables and upload the DFY sections verbatim into GPU-visible memory/registers.
- Risks: this is highly hardware-specific opaque data; accidental edits are almost impossible to review semantically; array contents, addresses, and `dfy_size` must stay in sync; register ordering looks critical; sentinel `{..., 0xFFFFFFFF}` termination is an implicit protocol callers must honor.
- Study notes: treat this as firmware-like payload, not normal logic. The actionable structure is the sequencing: pre-register programming, DFY section uploads, then HQD/MQD queue activation in `pwr_virus_table_post`.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/power_state.h`
- Purpose: defines the generic PowerPlay power-state object model used by the hardware manager and policy code.
- Important symbols: `pp_hw_power_state` is the backend-owned hardware blob header; `pp_power_state` is the full generic state with classification, validation, PCIe/display/memory/thermal/software/UVD sub-blocks and embedded hardware state.
- Classification/configuration: enums like `PP_StateUILabel`, `PP_StateClassificationFlag`, and `PP_MMProfilingState` encode policy labels and state intent. `PP_TemperatureRange` is reused broadly across the PM stack.
- Dependencies: standalone except for standard integer/bool types expected from kernel headers included elsewhere; `hwmgr.h` directly embeds and references these types.
- Integration role: this is the common representation that firmware/BIOS parsing populates and backend transitions consume. Linked-list nodes (`orderedList`, `allStatesList`) imply the core manages state collections explicitly.
- Risks: `PP_StateClassificationBlock.flags` is typed as a single enum, not the `PP_StateClassificationFlags` bitmask typedef, so callers must still treat it as bitwise flags; `PP_StateMemroyBlock` is misspelled and therefore stable API baggage; embedded `pp_hw_power_state hardware` means backend-specific layouts must fit agreed sizing rules.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/pp_debug.h`
- Purpose: small debugging/assertion helper header for PowerPlay code.
- Important symbols: `PP_ASSERT_WITH_CODE`, `PP_ASSERT`, `PP_DBG_LOG`, and `GET_FLEXIBLE_ARRAY_MEMBER_ADDR`.
- Dependencies: uses kernel logging/memory headers and overrides `pr_fmt` to prefix logs with `"amdgpu: [powerplay] "`.
- Integration role: provides uniform warning/debug behavior across the PM codebase and a helper for indexing into trailing-array table objects.
- Risks: assertion macros only warn; they do not halt execution unless `code` does so explicitly. `GET_FLEXIBLE_ARRAY_MEMBER_ADDR` assumes the caller already validated bounds and object layout.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/pp_endian.h`
- Purpose: endian-conversion wrappers for SMC/host data exchange.
- Important symbols: `PP_HOST_TO_SMC_UL/US`, `PP_SMC_TO_HOST_UL/US`, and in-place conversion macros.
- Dependencies: expects kernel byteorder helpers like `cpu_to_be32`, `be32_to_cpu`, `cpu_to_be16`, `be16_to_cpu` to be available via upstream includes.
- Integration role: documents that SMC-facing fields use big-endian encoding for 16/32-bit values and centralizes the conversion idiom.
- Risks: only 16-bit and 32-bit helpers are provided; callers must not assume 64-bit coverage. The in-place macros evaluate lvalues once but still rely on correct type width.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/pp_thermal.h`
- Purpose: default thermal-policy constants for SMU7-era code.
- Important symbols: `SMU7ThermalWithDelayPolicy`, `SMU7ThermalPolicy`, and `CTF_OFFSET_EDGE/HOTSPOT/HBM`.
- Dependencies: includes `power_state.h` for `PP_TemperatureRange`.
- Integration role: provides compile-time default temperature ranges and CTF offsets reused by thermal-control code.
- Risks: the arrays have only two entries and rely on positional interpretation by callers; the struct initializer omits the newer `sw_ctf_threshold` field, so it implicitly becomes zero.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/ppinterrupt.h`
- Purpose: minimal interrupt callback contract for PowerPlay-specific interrupt handling.
- Important symbols: `amd_thermal_irq`, `irq_handler_func_t`, and `pp_interrupt_registration_info`.
- Dependencies: none beyond standard integer types expected from surrounding kernel headers.
- Integration role: lets PM code register per-source callbacks with context and interrupt-vector metadata.
- Risks: callback signature exposes raw `iv_entry` data and generic `void *context`, so correctness depends on caller-side interpretation and lifetime management.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/rv_ppsmc.h`
- Purpose: Raven SMC message/result ID definitions for driver-to-firmware communication.
- Important symbols: `PPSMC_Result_*`, `PPSMC_MSG_*`, `PPSMC_Message_Count`, and the typedefs `PPSMC_Result` / `PPSMC_Msg`.
- Dependencies: none inside the file, but consumers must pair these IDs with SMU mailbox transport code.
- Integration role: this is a message ABI header. Driver code uses these numeric constants when issuing commands such as clock limits, power-gating, table transfers, resets, and state queries.
- Risks: message IDs are firmware ABI and must remain exact; `PPSMC_Msg` is `int` while result is `uint16_t`, so transport code must avoid sign/width mistakes.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu10.h`
- Purpose: SMU10-era firmware interface constants for feature bits, workload bits, firmware status, and table IDs.
- Important symbols: `FEATURE_*_BIT/MASK`, `WORKLOAD_PPLIB_*`, `FwStatus_t`, and `TABLE_*`.
- Dependencies: none explicit here, but these constants are consumed by SMU10 PM logic and table-transfer code.
- Integration role: documents how firmware exposes feature status through MP1 scratch registers and how driver-visible tables are numbered.
- Risks: most masks use `(1 << bit)`, which is only safe for bits below 32; this header defines feature bits up to 63, so high-bit masks here are logically width-limited unless callers widen them manually. `ENABLE_DEBUG_FEATURES` is globally defined by inclusion, which may have broad compile-time effects.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu10_driver_if.h`
- Purpose: SMU10 driver interface table layouts for watermarks, custom DPM tuning, and clock tables.
- Important symbols: `SMU10_DRIVER_IF_VERSION`, `FloatInIntFormat_t`, `DSPCLK_e`, `WatermarkRowGeneric_t`, `Watermarks_t`, `CustomDpmSettings_t`, `DpmClock_t`, and `DpmClocks_t`.
- Dependencies: standalone C type definitions; intended to be shared across driver/firmware boundary.
- Integration role: defines packed logical table content transferred via SMU table APIs, especially watermark programming and custom DPM coefficients.
- Risks: fixed-size level counts (`NUM_*_LEVELS`) are ABI commitments; changing them breaks table size/layout. `FloatInIntFormat_t` encodes fixed-point values explicitly, so callers must honor `numFractionalBits`.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu11_driver_if.h`
- Purpose: large SMU11 driver/firmware ABI header covering PPTables, metrics, watermarks, AVFS data, overdrive, activity monitor coefficients, feature masks, and control enums.
- Important symbols: `PPTable_t` is the dominant ABI structure; other key types are `SmuMetrics_t`, `OverDriveTable_t`, `Watermarks_t`, `DriverSmuConfig_t`, `AvfsDebugTable_t`, `AvfsFuseOverride_t`, and `DpmActivityMonitorCoeffInt_t`.
- Configuration surface: defines clock-domain counts, feature bits/masks, DPM override bits, I2C controller schema, AVFS math structs, table IDs, workload bits, and telemetry/throttler status bit positions.
- Dependencies: self-contained type definitions, but tightly coupled to SMU11 firmware expectations and external transport code that reads/writes numbered tables.
- Integration role: this is the primary firmware ABI contract for SMU11-class devices. Driver code populates/transfers `PPTable_t`, reads `SmuMetrics_t`, programs watermarks/overdrive, and interprets throttling/feature status via these layouts.
- Risks: structure packing and field order are critical; many arrays are dimensioned by macros and cannot drift independently; mask definitions mix `1` and `1ULL`, showing width sensitivity; comments note versioning discipline, but the actual `SMU11_DRIVER_IF_VERSION` define is commented out here, so version coordination must happen elsewhere.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu7.h`
- Purpose: SMU7-era common firmware/interface definitions: DPM limits, VR config encoding, PID controller, firmware header, and display config enums.
- Important symbols: `SMU7_MAX_LEVELS_*`, `SMU7_PIDController`, `SMU7_Firmware_Header`, `SMU7_FIRMWARE_HEADER_LOCATION`, VR config masks/shifts, and `DisplayConfig`.
- Dependencies: relies on macros such as `SMU__NUM_SCLK_DPM_STATE`, `SMU__NUM_MCLK_DPM_LEVELS`, `SMU__NUM_LCLK_DPM_LEVELS`, `SMU__NUM_PCIE_DPM_LEVELS` that are defined in variant-specific headers like `smu71.h`.
- Integration role: supplies shared constants/layouts used by multiple SMU7-family implementations and firmware image parsers.
- Risks: duplicated `SMU7_CONTEXT_ID_*` defines are harmless but noisy; cross-header dependence on variant macros means inclusion order and family matching matter; firmware-header offsets are raw ABI values and must match the binary image exactly.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu71.h`
- Purpose: Iceland/SMU71-specific extension of the SMU7 interface with scoreboard structures, soft-register layout, firmware header offsets, CAC tables, and variant constants.
- Important symbols: `SMU71_*` level/count macros, `SMU71_PIDController`, `SMU7_LocalDpmScoreboard`, `SMU7_VoltageScoreboard`, `SMU7_PCIeLinkSpeedScoreboard`, `SMU7_PowerScoreboard`, `SMU7_ThermalScoreboard`, `SMU71_SoftRegisters`, `SMU71_Firmware_Header`, and `SMU7_Local_Cac_Table`.
- Dependencies: conditionally packs only when not building SMC microcode; defines many macros that `smu7.h` expects. Also depends on `SMU__NUM_LCLK_DPM_LEVELS`, which is not defined in this file, so another variant/header must provide it.
- Integration role: describes the in-memory firmware data structures and live scoreboards the host/SMC code share for SMU71-class parts.
- Risks: heavy conditional compilation (`SMU__DGPU_ONLY`, `SMU__VARIANT__ICELAND`, `SMC_MICROCODE`) means layout can change by build context; function pointers embedded in `SMU7_LocalDpmScoreboard` are notable firmware-side implementation hooks and not host-safe serialized data; unresolved macro dependencies make this header fragile if included standalone.
