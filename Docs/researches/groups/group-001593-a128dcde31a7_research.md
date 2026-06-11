## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu71_discrete.h`
Purpose: packed ABI header for SMU7.1 discrete-GPU power-management tables, scoreboards, fuse data, fan policy, MC timing/register tables, and CAC/logging payloads. It extends `smu71.h` and is explicitly dual-used by host code and non-`SMC_MICROCODE` firmware-facing layouts.

Important symbols/configuration: `VDDC_ON_SVI2`/`VDDCI_ON_SVI2`/`MVDD_ON_SVI2`; the core `SMU71_Discrete_DpmTable`; per-domain level structs (`GraphicsLevel`, `MemoryLevel`, `LinkLevel`, `UvdLevel`, `ExtClkLevel`); `SMU71_Discrete_MCRegisters`; `SMU71_Discrete_FanTable`; runtime scoreboards such as `SMU71_MclkDpmScoreboard`, `SMU71_UlvScoreboard`, `SMU71_VddGfxScoreboard`, `SMU71_AcpiScoreboard`; packed fuse/log/CAC structs. Conditional `SMU__DYNAMIC_MCARB_SETTINGS` and `SMU__DGPU_ONLY` change available types and array sizes.

Dependencies/integration role: depends on `smu71.h` for shared constants like level counts, PID controller type, and DTE dimensions. This file is the concrete discrete board contract: driver-populated tables, firmware-read offsets, and telemetry/log buffers must all agree byte-for-byte.

Risks: layout fragility from `#pragma pack`; many fields are raw register images or small enums without type safety; function-pointer fields inside scoreboards are ABI-sensitive; conditional compilation can silently alter structure presence; naming is inconsistent across generations (`padding`, `padding1`, etc.), making diff-based maintenance error-prone.

Study notes: treat `SMU71_Discrete_DpmTable` as the anchor, then map referenced sub-structs. The scoreboards reveal runtime controller state, while `PmFuses`, CAC, and log structs show calibration and telemetry channels that later generations retain with incremental evolution.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu72.h`
Purpose: common SMU7.2 header defining cross-cutting constants, firmware header layout, PID/hysteresis/scoreboard types, voltage abstractions, power telemetry structs, clock-gating masks, VR config encoding, and clock-stretcher/CKS tables.

Important symbols/configuration: dimension macros (`SMU__NUM_*`, `SMU72_MAX_LEVELS_*`), `SMU72_PIDController`, `SMU7_LocalDpmScoreboard`, `SMU7_VoltageScoreboard`, `SMU7_PowerScoreboard`, `SMU7_ThermalScoreboard`, `SMU72_SoftRegisters`, `SMU72_Firmware_Header`, `DisplayConfig`, clock-gating bitmasks, `VRCONF_*`, and stretcher structs `SMU_ClockStretcherDataTable` / `SMU_CKS_LOOKUPTable`.

Dependencies/integration role: standalone type/macro base consumed by `smu72_discrete.h`. Firmware header offsets (`SoftRegisters`, `DpmTable`, `FanTable`, etc.) make this an ABI map for locating binary tables inside the SMU image.

Risks: packed layouts plus embedded function pointers in scoreboards make host/firmware separation delicate; typo-like field names such as `sparesasfsdfd` suggest long-lived legacy ABI; several masks/shifts are hand-maintained and vulnerable to copy/paste errors; `FEATURE_*`-style config is spread across unrelated macros rather than enums.

Study notes: this file is the generation baseline. Compare it against `smu73.h`/`smu74.h`/`smu75.h` to see the transition from structured per-rail voltages to packed voltage encodings and later AVFS additions.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu72_discrete.h`
Purpose: SMU7.2 discrete-specific packed table definitions layered on `smu72.h`, covering all DPM levels, ACPI/ULV states, MC timing/register data, fan control, scoreboards, fuses, CAC/logging, and PM status.

Important symbols/configuration: `SMIO_Pattern`/`SMIO_Table`; `SMU72_Discrete_DpmTable` as the central firmware table; structured `SMU_VoltageLevel` use in graphics/memory/UVD/ext-clock levels; added multimedia level counts (`UvdLevelCount`, `VceLevelCount`, `AcpLevelCount`, `SamuLevelCount`); clock stretcher and CKS tables embedded at the end of DPM; scoreboards for MCLK, ULV, VddGfx, TDC, package power, BAPM, ACPI; `SMU72_Discrete_PmFuses`; `SMU7_Discrete_Pm_Status_Table`.

Dependencies/integration role: depends on `smu72.h` for common controllers, voltage type, constants, and firmware-header-compatible subtables. It is the concrete binary payload presumably referenced by `SMU72_Firmware_Header::DpmTable`, `FanTable`, `PmFuseTable`, and similar offsets.

Risks: the DPM table is large and version-sensitive; mixed reuse of `SMU7_*` names inside an `smu72` file obscures which pieces are generic versus generation-specific; thermal and power-limit fields are numerous and lightly typed; changes to `SMU_VoltageLevel` semantics would cascade across almost every state struct.

Study notes: compared with `smu71_discrete.h`, SMU72 consolidates voltage handling via `SMU_VoltageLevel` and adds richer runtime/power-limit scoreboards. The PM status table is useful for understanding what the firmware accumulates over time.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu73.h`
Purpose: common SMU7.3 header for another ASIC generation, keeping the same broad role as `smu72.h` while changing some data encodings and adding AVFS/VFT support.

Important symbols/configuration: `SMU73_MAX_LEVELS_*`, `SMU73_PIDController`, `SMU7_LocalDpmScoreboard` with FPS/LED tracking, packed `SMU_VoltageLevel` bitfield encoding via `VDDC_MASK`/`VDDCI_MASK`/`PHASES_MASK`, `SMU73_SoftRegisters`, `SMU73_Firmware_Header`, clock-gating and VR config masks, `AgmAvfsData_t`, `VFT_TABLE_t`, and AVFS-related enums.

Dependencies/integration role: base include for `smu73_discrete.h`; firmware header offsets again expose how host code finds DPM/fan/fuse/clock-stretcher/VFT tables inside firmware.

Risks: switching `SMU_VoltageLevel` from struct form in SMU72 to packed `uint32_t` here is a major semantic hazard; comments use C++-style `//` and inconsistent formatting, which hints at manual forward-porting; pointer fields remain inside packed scoreboards, so host-only use must stay clearly separated from firmware-resident data.

Study notes: the packed voltage format is the most important delta from SMU72. AVFS/VFT types introduced here foreshadow the larger AVFS tables in SMU74/75.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu73_discrete.h`
Purpose: discrete SMU7.3 table definitions, including DPM states, thermals, Gemini/liquid/VR/PLX sensor fields, scoreboards, AVFS-capable fuse data, CAC/logging, and PM status.

Important symbols/configuration: `SMU73_Discrete_DpmTable` is substantially expanded with multiple temperature limits, fan gains, I2C sensor addresses, Gemini aperture fields, and clock-stretcher/CKS tables. `SMU73_Discrete_MCArbDramTimingTableEntry` adds `TRRDS`/`TRRDL`; `SMU73_Discrete_PmFuses` adds AVFS data (`VFT_Temp`, `VFT_ATE`, `AVFS_GB`, `P2V`, `EnabledAvfsModules`); `SMU7_Discrete_Pm_Status_Table` tracks multiple thermal loops.

Dependencies/integration role: consumes `smu73.h` macros/types and supplies the generation-specific discrete firmware payload. The added sensor/I2C/Gemini fields show tighter board-platform coupling than earlier headers.

Risks: very dense thermal/platform data with many bare integer fields and sparse comments; multiple external sensor addresses/lines increase board-specific misconfiguration risk; reuse of generic `SMU7_*` typedef names in a generation-specific file complicates static analysis and grep-based auditing.

Study notes: this file is where SMU73 meaningfully diverges from older discrete layouts: more external thermal domains, AVFS fuse content, and platform-specific dual-GPU/Gemini support.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu74.h`
Purpose: common SMU7.4 header for a later discrete generation, keeping the SMU7 family ABI concepts while adding more AVFS-related firmware-header offsets and clock-gating bits.

Important symbols/configuration: `SMU74_MAX_LEVELS_*`, `SMU74_PIDController`, scoreboards similar to SMU73, packed `SMU_VoltageLevel`, `SMU74_SoftRegisters` with `AllowMvddSwitch` and `Activity_Weight`, `SMU74_Firmware_Header` with new `VftTable`, `AvfsTable`, `AvfsCksOffGbvTable`, `AvfsMeanNSigma`, `AvfsSclkOffsetTable`, plus AVFS helper structs (`AVFS_Margin_t`, `GB_VDROOP_TABLE_t`, `AVFS_meanNsigma_t`, `AVFS_Sclk_Offset_t`).

Dependencies/integration role: included by `smu74_discrete.h`; also pulled in indirectly by `smu7_common.h`. It defines the binary-table directory for firmware images and shared controller/telemetry building blocks.

Risks: many near-duplicate macros between SMU73/74/75 increase drift risk; packed voltage encoding still relies on external bit-mask discipline; firmware header field growth means older tooling could misread later images if keyed only by offsets.

Study notes: compare the firmware header to SMU73 and SMU75: SMU74 is the point where AVFS-related tables become first-class firmware sections rather than just fuse payload extensions.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu74_discrete.h`
Purpose: discrete SMU7.4 DPM/firmware payload definitions, with stronger AVFS and PLL-programming support than older discrete headers.

Important symbols/configuration: `sclkFcwRange_t`, `SMU_SclkSetting`, and `SMU74_Discrete_GraphicsLevel`/`ACPILevel` now embed explicit PLL/FCW programming info rather than just frequencies and register snapshots. `SMU74_Discrete_DpmTable` adds `DisplayWatermark[mclk][sclk]`, thermal/fan start-stop fields, AVFS/GB droop tables, and PLL-range tables. `SMU7_GfxCuPgScoreboard` appears here, exposing CU power-gating runtime state.

Dependencies/integration role: builds on `smu74.h` types/constants and is likely the concrete blob located via `SMU74_Firmware_Header`. It bridges high-level DPM policy to exact clock-programming parameters and AVFS calibration tables.

Risks: this file mixes policy, telemetry, board parameters, and hardware programming coefficients in one packed layout; FCW/PLL tables are numerically brittle; duplicated `#pragma pack(pop)` at end plus earlier `push` requires careful inclusion discipline; DIDT/Vdroop masks at the bottom are easy to misuse because they are raw bit constants.

Study notes: this is a good entry point for understanding the SMU shift from “frequency target tables” to “frequency plus exact synthesizer programming tables.” The CU PG scoreboard and AVFS tables show new runtime control surfaces.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu75.h`
Purpose: common SMU7.5 header continuing the SMU74 model, with updated firmware header sections, power-sharing support, and optional SCKS-related definitions.

Important symbols/configuration: `SMU75_MAX_LEVELS_*`, `SMU75_PIDController`, local DPM scoreboard with `EnableModeSwitchRLCNotification` and optional `ScksClampMode`, packed `SMU_VoltageLevel`, `SMU75_SoftRegisters`, `SMU75_Firmware_Header` with additional AVFS/power-sharing sections, `VFT_TABLE_t` with optional `ScksCell`, `Power_Sharing_t`, and the same VR/clock-stretcher/AVFS support macros.

Dependencies/integration role: base include for `smu75_discrete.h`. Conditional `SMU__FIRMWARE_SCKS_PRESENT__1` affects layout, so the shared header is part of the firmware/driver ABI contract, not just a convenience include.

Risks: conditional fields inside packed structs are especially dangerous for ABI compatibility; one macro is suspiciously inconsistent (`FEATURE_FAST_PPT_MASK` uses `FAST_PPT_BIT`, not `FEATURE_FAST_PPT_BIT` as named elsewhere); many fields have minimal documentation beyond generation knowledge.

Study notes: SMU75 mostly refines SMU74 rather than redesigning it. The notable additions are SCKS hooks and explicit power-sharing table support in the firmware header.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu75_discrete.h`
Purpose: discrete SMU7.5 DPM and telemetry layout definitions, extending SMU74-style PLL/AVFS machinery with SCKS thresholds, richer MC timing, AutoWattMan status, and power-sharing state.

Important symbols/configuration: `SMU75_Discrete_GraphicsLevel` adds `ScksStretchThreshVid`; `SMU75_Discrete_MemoryLevel` exposes MCLK FCW/postdiv values; `SMU75_Discrete_MCArbDramTimingTableEntry` grows to five `uint32_t` timing/control words; `SMU75_Discrete_DpmTable` ends with FCW range tables and AVFS/VDROOP tables; `SMU7_PkgPwrLimitScoreboard` adds power-sharing counters and energy accounting; `SMU7_Discrete_AutoWattMan_Status_Table` appears; `SMU75_Discrete_PmFuses` adds versioning and `BtcGbv_CksOff`.

Dependencies/integration role: depends on `smu75.h` and concretizes the tables referenced by `SMU75_Firmware_Header`. It is the most feature-rich SMU7 discrete layout in this subset.

Risks: struct growth is substantial, so any consumer assuming earlier-generation sizes will break; several fields remain opaque (`Reserved`, `padding`, raw thresholds); packed arrays keyed by thermal-loop count and DPM dimensions make silent off-by-one mistakes costly.

Study notes: focus on the evolution from SMU74: SCKS-aware graphics levels, expanded MC timing, AutoWattMan stats, and package-power sharing telemetry are the main deltas.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_common.h`
Purpose: umbrella include for SMU7 discrete powerplay code, pulling in the SMC message definitions, CGS/common interfaces, register header sets, and the SMU74 generation-specific table headers.

Important symbols/configuration: no new types are defined; the important content is the include graph: `smu7_ppsmc.h`, `cgs_common.h`, SMU register headers (`smu_7_1_3_*`, `gmc_8_1_*`, `bif_5_0_*`, `dce_10_0_*`, `gfx_8_0_*`, `oss_3_0_*`), plus `smu74.h` and `smu74_discrete.h`.

Dependencies/integration role: this header centralizes the exact register-definition and SMU-table generation chosen for the surrounding powerplay implementation. It ties policy structs to hardware register namespaces.

Risks: hardwiring `smu74.h`/`smu74_discrete.h` in a “common” header suggests this common layer is actually ASIC-family-specific; include-order and macro pollution risks are high because many large register headers are imported transitively.

Study notes: useful mainly for understanding compile-time wiring: code including `smu7_common.h` gets both generic SMC command IDs and one concrete discrete table generation plus a large MMIO register surface.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_discrete.h`
Purpose: earlier SMU7 discrete packed ABI header, defining soft registers, DPM levels, ACPI/ULV state, MC timing/register tables, fan data, and PM fuses for a pre-SMU72 layout.

Important symbols/configuration: `SMU7_SoftRegisters`; per-rail voltage table structs instead of packed voltage encoding; `SMU7_Discrete_DpmTable` with explicit `VddcLevel`/`VddciLevel`/`MvddLevel` arrays and multimedia interval fields; `SMU7_Discrete_PMFuses`; classic `BAPMTI_R/RC` thermal matrices. Naming is older and shorter (`UpH`, `DownH`, `DownT`, `FpsHighT`, `LowSclkInterruptT`).

Dependencies/integration role: depends on `smu7.h`. It appears to be the baseline discrete power table before later generation-specific headers split out richer common/discrete layers.

Risks: field abbreviations make semantics harder to audit; older naming and layout differ subtly from later `smu71+` headers, so cross-generation copy/paste is risky; no firmware header struct is present here, so location/ownership is defined elsewhere.

Study notes: compare this file to `smu71_discrete.h` to see the family’s refactoring path. This older header is useful for spotting which concepts were stable from the start: DPM levels, soft registers, MC timing tables, and fuse-driven power policy.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_fusion.h`
Purpose: packed ABI header for SMU7 “fusion” parts rather than discrete GPUs, defining APU-style graphics/GIO/UVD/ext-clock/ACPI/NB DPM tables.

Important symbols/configuration: `SMU7_Fusion_GraphicsLevel`, `SMU7_Fusion_GIOLevel`, `SMU7_Fusion_UvdLevel`, `SMU7_Fusion_ExtClkLevel`, `SMU7_Fusion_ACPILevel`, `SMU7_Fusion_NbDpm`, `SMU7_Fusion_DpmTable`, and `SMU7_Fusion_GIODpmTable`. DTE constants differ materially from discrete (`SOURCES=5`, `SINKS=3`, CPU thermal entities present).

Dependencies/integration role: depends on `smu7.h` and reuses `SMU7_PIDController`/shared max-level macros. It represents a distinct platform contract where NB/GIO clocks and NB power states matter more than discrete board rails.

Risks: same `SMU7_SoftRegisters` name as in `smu7_discrete.h` but different layout/content, so include mixing would be dangerous; fusion/discrete semantics differ enough that generic code must be very careful about shared typedef names.

Study notes: this file shows how much of the SMU7 infrastructure was reused across APU and dGPU parts while swapping out the DPM domains. GIO/NB-specific structs are the key difference.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_ppsmc.h`
Purpose: command and status protocol definition for the SMU/SMC interface used by SMU7-family powerplay code.

Important symbols/configuration: result codes (`PPSMC_Result_*`), system/state/thermal/fan flags, huge command ID table (`PPSMC_MSG_*`), event-status bits, and message/result typedefs (`PPSMC_Msg`, `PPSMC_Result`). Commands cover DPM enable/disable, power gating, UVD/VCE/ACP/SAMU states, logging, AVFS, CU power gating, DRAM address handoff, secure register access, and more.

Dependencies/integration role: independent packed protocol header included by `smu7_common.h`. It is the control-plane counterpart to the packed DPM/fuse tables: tables describe state, message IDs trigger firmware actions.

Risks: this is effectively an ABI spec encoded as macros; duplicate or misused numeric IDs would be catastrophic; command namespace is large and flat; some message constants use `uint32_t` while most use `uint16_t`, which is easy to overlook; no enum typing or grouping enforcement exists.

Study notes: start with command families by numeric ranges rather than reading linearly. The presence of AVFS, DRAM logging, CU PG, and BACO messages helps identify which later table fields have matching runtime control paths.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu8.h`
Purpose: minimal SMU8 common header defining the firmware image header and one multimedia power log structure.

Important symbols/configuration: `SMU8_Firmware_Header`, `SMU8_MultimediaPowerLogData`, and address/location constants `SMU8_FIRMWARE_HEADER_LOCATION`, `SMU8_UNBCSR_START_ADDR`, `SMN_MP1_SRAM_START_ADDR`. `ENABLE_DEBUG_FEATURES` is globally defined here.

Dependencies/integration role: this is the simplest generation header in the subset, acting mainly as a firmware layout descriptor and shared include base for `smu8_fusion.h`.

Risks: globally defining `ENABLE_DEBUG_FEATURES` in a public header can have broad compile-time side effects; no typedef aliases are provided for the structs, unlike many SMU7 headers.

Study notes: SMU8 differs from SMU7 by exposing much less policy structure here; likely more detailed tables live in other headers not shown in this subset.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu8_fusion.h`
Purpose: SMU8 fusion/APU clock-table and lightweight scoreboard definitions.

Important symbols/configuration: `SMU8_GfxCuPgScoreboard`, `SMU8_Port80MonitorTable`, power-management bitfield masks for separation/C-state/P-state control, and a hierarchy of breakdown tables: `SMU8_Fusion_ClkLevel`, `Sclk/Lclk/Eclk/Vclk/Dclk/AclkBreakdownTable`, collected under `SMU8_Fusion_ClkTable`.

Dependencies/integration role: depends on `smu8.h`. Unlike SMU7 fusion headers, this file is clock-table-centric and does not define a full DPM policy blob in the visible excerpt.

Risks: many clock domains share the same struct shape, so indexing/mask mismatches are easy; port80 monitoring fields imply optional debug/trace plumbing that must agree with firmware consumers.

Study notes: treat this as a clock decomposition header rather than a full PM framework. The repeated breakdown table pattern suggests firmware consumes fixed-size per-domain arrays with valid masks and max indices.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu9.h`
Purpose: compact SMU9 common header for firmware feature-bit definitions, workload masks, ULV client masks, and a firmware status scratch-register layout.

Important symbols/configuration: `FEATURE_*_BIT` / `FFEATURE_*_MASK` definitions for DPM, AVFS, thermal, fan, LED, EDC, PCC, etc.; workload bit definitions; ULV client masks; `FwStatus_t` bitfield struct mapping current/target levels for several clocks (`GFXCLK`, `UVD`, `VCE`, `LCLK`, `MP0CLK`, `UCLK`, `SOCCLK`, `DCEFCLK`).

Dependencies/integration role: standalone SMU9 protocol/config header, analogous in spirit to SMU7 feature and scratch-register macros but much more compact and feature-bit oriented.

Risks: one mask macro is inconsistent (`FEATURE_FAST_PPT_MASK` references `FAST_PPT_BIT`, which is not defined in the visible file); C bitfields in `FwStatus_t` are compiler/layout-sensitive, though packing is enabled; feature count assumptions are hard-coded at 32.

Study notes: the visible SMU9 interface is more abstract than SMU7’s bulky packed tables. It looks like later generations moved more policy behind firmware-managed feature bits and scratch status rather than exposing large host-defined DPM structs.
