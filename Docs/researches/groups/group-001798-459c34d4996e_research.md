## `sources/bpf-next/drivers/gpu/drm/radeon/sid.h`
- Purpose: Southern Islands (SI) Radeon register/bitfield catalog plus PM4/DMA packet encodings. It is a hardware ABI header, not logic.
- Important symbols: chip “golden” `GB_ADDR_CONFIG` constants; SMC/clock/thermal/MMU/MC/display/interrupt register addresses; packet builders `PACKET0`, `PACKET2`, `PACKET3`, `DMA_PACKET`; event opcodes like `VGT_EVENT_INITIATOR`; tiling/layout encodings under `GB_TILE_MODE0`.
- Dependencies: consumers need MMIO helpers and shared packet macros/constants such as `RADEON_PACKET_TYPE0`, `RADEON_PACKET_TYPE3`, and `REG_SET`, which are not defined here.
- Integration role: foundational include for SI-family driver code that programs clocks, VM, interrupts, command processor rings, UVD/VCE, PCIe, and display/audio blocks.
- Risks: extremely low-level and family-specific; many fields are raw shifts/masks with no type safety; some addresses are reused in hardware windows; misuse of packet macros or wrong register family can corrupt hardware state.
- Study notes: read it by subsystem clusters, not linearly: SMC/clocking, thermal/power, VM/MC, display/interrupts, graphics/CP, DMA/UVD/VCE, then packet encodings.

## `sources/bpf-next/drivers/gpu/drm/radeon/sislands_smc.h`
- Purpose: packed firmware-facing ABI for SI Islands SMC state tables, fan/CAC/MC timing data, plus host-side SMC access function prototypes.
- Important symbols: `SISLANDS_SMC_HW_PERFORMANCE_LEVEL`, `SISLANDS_SMC_STATETABLE`, `PP_SIslands_FanTable`, `PP_SIslands_CacConfig`, `SMC_SIslands_MCRegisters`, `SMC_SISLANDS_SPLL_DIV_TABLE`; firmware header offsets such as `SISLANDS_SMC_FIRMWARE_HEADER_stateTable`.
- Dependencies: includes `ppsmc.h`; function prototypes depend on `struct radeon_device`, `PPSMC_Result`, and `PPSMC_Msg`.
- Integration role: defines the exact binary layout copied into SMC SRAM/firmware tables and the control surface for starting, stopping, loading, and messaging the SMC.
- Risks: `#pragma pack(push, 1)` means layout drift is fatal; flexible-array `SISLANDS_SMC_SWSTATE.levels[]` requires careful allocation/sizing; all offsets are firmware ABI, so host/firmware version mismatch is a major hazard.
- Study notes: map fields back to `sid.h` register names: many `vCG_*`, `vMPLL_*`, voltage, watermark, and throttle fields are precomputed register images rather than abstract policy values.

## `sources/bpf-next/drivers/gpu/drm/radeon/smu7.h`
- Purpose: shared SMU7 firmware ABI definitions common to later power-management tables.
- Important symbols: level-count limits like `SMU7_MAX_LEVELS_GRAPHICS`; config masks like `SMU7_SCLK_DPM_CONFIG_MASK`; `SMU7_PIDController`; `SMU7_Firmware_Header`; `DisplayConfig` enum; firmware base `SMU7_FIRMWARE_HEADER_LOCATION`.
- Dependencies: several limits are aliases to external macros such as `SMU__NUM_SCLK_DPM_STATE`, `SMU__NUM_MCLK_DPM_LEVELS`, `SMU__NUM_PCIE_DPM_LEVELS`, not defined here.
- Integration role: base include for both discrete and fusion SMU7 table headers; standardizes header layout and controller/table sizing.
- Risks: `SMU7_CONTEXT_ID_SMC` and `SMU7_CONTEXT_ID_VBIOS` are redundantly defined twice; correctness depends on external `SMU__NUM_*` values matching firmware expectations; packed structs make ABI mismatches easy.
- Study notes: this file is the common vocabulary layer; the real per-platform payloads live in `smu7_discrete.h` and `smu7_fusion.h`.

## `sources/bpf-next/drivers/gpu/drm/radeon/smu7_discrete.h`
- Purpose: packed SMU7 DPM/thermal/voltage/fan/fuse table layout for discrete GPUs.
- Important symbols: `SMU7_SoftRegisters`; per-domain level structs like `SMU7_Discrete_GraphicsLevel`, `MemoryLevel`, `LinkLevel`, `UvdLevel`; master table `SMU7_Discrete_DpmTable`; MC register/timing tables; `SMU7_Discrete_PmFuses`.
- Dependencies: includes `smu7.h` and relies heavily on external `SMU__NUM_*` dimensions for array sizes and table shape.
- Integration role: this is the host-to-firmware binary contract for discrete-powerplay setup, covering clocks, voltages, throttling intervals, BAPM/DTE thermal coefficients, and memory controller programming.
- Risks: many count fields must stay consistent with fixed-size arrays; comments show omitted/disabled fields, so consumers must match this exact revision; any firmware/header mismatch breaks parsing silently at runtime.
- Study notes: the table is organized by resource domain first, then global policy/timers; `StateInfo` is a compact derived-state view, while `DpmTable` holds the full policy database.

## `sources/bpf-next/drivers/gpu/drm/radeon/smu7_fusion.h`
- Purpose: packed SMU7 DPM ABI for fusion/APU parts, with a different resource model from discrete GPUs.
- Important symbols: fusion `SMU7_SoftRegisters`; `SMU7_Fusion_GraphicsLevel`, `GIOLevel`, `UvdLevel`, `ExtClkLevel`, `ACPILevel`, `NbDpm`; master tables `SMU7_Fusion_DpmTable` and `SMU7_Fusion_GIODpmTable`.
- Dependencies: includes `smu7.h`; depends on `SMU__NUM_SCLK_DPM_STATE` and shared SMU7 max-level constants.
- Integration role: firmware-facing description of graphics/GIO/UVD/VCE/ACP/SAMU DPM behavior for integrated platforms, including DRAM logging and NB power-state interactions.
- Risks: this header defines `struct SMU7_SoftRegisters` with the same name used in `smu7_discrete.h`, so including both in one TU would conflict; packed layout again makes version skew dangerous.
- Study notes: compared with discrete, fusion shifts emphasis from separate VDDC/VDDCI/MVDD tables to NB/GIO coordination and simpler voltage descriptors.

## `sources/bpf-next/drivers/gpu/drm/radeon/sumo_dpm.c`
- Purpose: full DPM implementation for Sumo-family APUs, including BIOS parsing, register programming, power-state transitions, clock/power gating, thermal thresholds, and boost/SMU coordination.
- Important symbols: state accessors `sumo_get_ps`/`sumo_get_pi`; enable/disable flow `sumo_dpm_init`, `sumo_dpm_enable`, `sumo_dpm_set_power_state`, `sumo_dpm_disable`; BIOS parsers `sumo_parse_sys_info_table` and `sumo_parse_power_table`; programming helpers for BSP/AT/TP/voltage/dividers; boost handling via `BOOST_DPM_LEVEL`.
- Dependencies: uses Radeon core/MMIO helpers, ATOM BIOS tables, `r600_calculate_u_and_p`, clock-divider queries, UVD clock APIs, and SMU helpers from `sumo_smc.c`; register names come from `sumod.h`.
- Integration role: platform policy engine that translates ATOM PowerPlay and integrated-system-info tables into live DPM register state and SMU notifications.
- Risks: heavy reliance on BIOS table validity and magic defaults; several helpers silently return on failures such as divider lookup; boost uses special level `7` even though normal hardware levels are capped at 5, so code paths must treat it specially; many state transitions rely on polling without explicit timeout errors.
- Study notes: the main runtime path is `pre_set` -> optional dynamic patching -> `set_power_state` register reprogramming -> `post_set`; the data path is BIOS parse -> `sumo_power_info` population -> boot/ACPI/current/requested state snapshots.

## `sources/bpf-next/drivers/gpu/drm/radeon/sumo_dpm.h`
- Purpose: internal Sumo DPM data model, defaults, and cross-file prototypes.
- Important symbols: `struct sumo_pl`, `struct sumo_ps`, `struct sumo_sys_info`, `struct sumo_power_info`; policy flags `SUMO_POWERSTATE_FLAGS_FORCE_NBPS1_STATE` and `SUMO_POWERSTATE_FLAGS_BOOST_STATE`; default tuning constants like `SUMO_GICST_DFLT`, `SUMO_SST_DFLT`, `SUMO_GFXPOWERGATINGT_DFLT`.
- Dependencies: includes `atom.h` and `radeon.h`; exposes APIs implemented across `sumo_dpm.c` and `sumo_smc.c`.
- Integration role: shared contract between the Sumo DPM policy code and its SMU support code, carrying parsed BIOS data, runtime state, and feature toggles.
- Risks: small fixed arrays (`SUMO_MAX_HARDWARE_POWERLEVELS`, `SUMO_MAX_NUMBER_VOLTAGES`) mean parser assumptions are tight; mutable booleans in `sumo_power_info` gate major hardware behavior and must be initialized coherently.
- Study notes: read this first when studying `sumo_dpm.c`; it explains what a “power state” means for this platform and where persistent runtime state lives.

## `sources/bpf-next/drivers/gpu/drm/radeon/sumo_smc.c`
- Purpose: Sumo-side SMU/RCU helper layer for service-message dispatch, M3 arbiter programming, alt-VDDNB notifications, boost timer setup, TDP limit programming, and firmware-version reads.
- Important symbols: `sumo_send_msg_to_smu`, `sumo_initialize_m3_arb`, `sumo_smu_notify_alt_vddnb_change`, `sumo_enable_boost_timer`, `sumo_set_tdp_limit`, `sumo_boost_state_enable`, `sumo_get_running_fw_version`; service IDs `SUMO_SMU_SERVICE_ROUTINE_*`.
- Dependencies: MMIO/RCU access macros from Radeon core and register definitions from `sumod.h`; runtime policy comes from `sumo_power_info`.
- Integration role: narrow bridge from DPM policy to firmware-controlled behavior. `sumo_dpm.c` uses this for boost, power-gating init, alternate NB voltage behavior, and firmware introspection.
- Risks: polling loops do not report timeout/failure, so hangs degrade into silent misprogramming; `sumo_set_tdp_limit` only maps indices `0,1,2,3,4,7`, and the default path leaves `regoffset` at zero, which is dangerous if an unexpected index reaches it.
- Study notes: this file is intentionally small; most complexity is in register/message sequencing rather than algorithms.

## `sources/bpf-next/drivers/gpu/drm/radeon/sumod.h`
- Purpose: Sumo-specific power-management and SMU/RCU register definitions used by `sumo_dpm.c` and `sumo_smc.c`.
- Important symbols: RCU power-gating/boost/M3 arbiter registers; MMIO blocks for SCLK/DCLK/VCLK/DPM control; state index fields in `TARGET_AND_CURRENT_PROFILE_INDEX`; deep-sleep, voltage, thermal, and BSP/AT programming fields.
- Dependencies: pure macro header; consumers need MMIO helpers like `RREG32`, `WREG32`, `RREG32_RCU`, `WREG32_RCU`.
- Integration role: hardware vocabulary for the Sumo DPM implementation, analogous to `sid.h` but much narrower and platform-specific.
- Risks: overlapping definitions reflect indexed or aliased hardware windows, e.g. `RCU_PWR_GATING_CNTL_5`/`MCU_M3ARB_INDEX` and `RCU_GPU_BOOST_DISABLE`/`MCU_M3ARB_PARAMS`; misuse of those aliases would target the wrong functional block.
- Study notes: pair this with the call sites in `sumo_dpm.c` and `sumo_smc.c`; the macros become much clearer when traced from actual programming sequences.
