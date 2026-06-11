## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu14_driver_if_v14_0.h`
- Purpose: master SMU14 driver/firmware ABI header for dGPU power management. It defines PPTable layout, feature bits, telemetry/metrics tables, OverDrive payloads, I2C request formats, and table-transfer IDs used through SMU messages.
- Important symbols/config: `PPTABLE_VERSION 0x1B`; many DPM level constants; `FEATURE_*_BIT` map 64 firmware features; `TABLE_*` IDs define transfer-table selectors; `PPTable_t` aggregates `PFE_Settings_t`, `SkuTable_t`, `CustomSkuTable_t`, `BoardTable_t`; `SmuMetrics_t`, `DriverInfoTable_t`, `OverDriveTable_t`, `SwI2cRequestExternal_t` are key host-visible payloads.
- Dependencies: relies on fixed-width integer typedefs and shared SMU message transport elsewhere; internal struct coupling is extensive (`SkuTable_t` embeds `DpmDescriptor_t`, `BootValues_t`, `MsgLimits_t`, `OverDriveLimits_t`, AVFS helper structs, etc.).
- Integration role: this is the binary contract for DRAM<->SMU table exchange. Driver code that issues `TransferTable*`, reads metrics, configures OverDrive, or builds board/SKU tables must match these layouts exactly.
- Risks: extremely ABI-sensitive. Comments explicitly require bumping `PPTABLE_VERSION` when `SkuTable_t` or `BoardTable_t` changes; many fields encode IEEE floats inside integer storage; multiple “SMU internal use/MMHubPadding” regions must not be repurposed; bitmask macros sometimes use `1 << bit` and sometimes `1ULL << bit`, so width assumptions matter.
- Study notes: read top-down as layers: feature bits and enums, transport/helper structs, policy tables (`PFE_Settings_t`, `SkuTable_t`, `BoardTable_t`), then runtime tables (`DriverSmuConfig*`, `DriverInfoTable_t`, `SmuMetrics_t`, `Watermarks*`, `AvfsDebug*`). The header is effectively the schema for all SMU14 table traffic.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu14_driver_if_v14_0_0.h`
- Purpose: lighter SMU14 interface for an APU-style PMFW path, centered on display clocks, watermarks, custom DPM tuning, DPM clock tables, and a compact metrics table.
- Important symbols/config: `FloatInIntFormat_t`; `Watermarks_t` with `WM_SOCCLK`/`WM_DCFCLK`; `CustomDpmSettings_t`; `DpmClocks_t` and versioned `DpmClocks_t_v14_0_1`; `SmuMetrics_t` exposing CPU/GFX/IPU/DRAM bandwidth and throttle residency counters; `TABLE_*` indices enumerate firmware tables.
- Dependencies: self-contained types only; shares naming patterns with PMFW headers that include it.
- Integration role: host-side schema for table transfers and metrics retrieval on SMU14 PMFW variants that need display watermark programming and custom DPM coefficients instead of the large dGPU PPTable.
- Risks: version drift is explicit via `DpmClocks_t_v14_0_1`; callers must know which struct variant matches firmware. Workload bits differ from larger dGPU interfaces, so reusing masks across generations would be unsafe.
- Study notes: compare `DpmClocks_t` vs `_v14_0_1` first; that shows how VCN0/VCN1 split handling evolved. The `TABLE_*` IDs explain which structs are intended for BIOS, driver, or tools.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu15_driver_if_v15_0_0.h`
- Purpose: SMU15 driver-interface header, largely mirroring the SMU14 APU-style interface but updated terminology for NPU/AIE.
- Important symbols/config: `DpmClocks_t`; `SmuMetrics_t` with `NpuclkFrequency`, `NpuBusy[8]`, `NpuPower`, `AieclkFrequency`, `NpuReads/Writes`; `Watermarks_t`, `CustomDpmSettings_t`, workload bits, and `TABLE_*` IDs.
- Dependencies: standalone data layout header intended to be included by SMU15 PMFW wrappers.
- Integration role: defines the table and metrics payloads exchanged between SMU15 firmware and host components.
- Risks: close similarity to SMU14 headers invites accidental cross-use, but field semantics changed (`IPU`/`MPIPU` became `NPU`/`AIE`, throttle residency fields changed names). Table numbering comments also differ slightly.
- Study notes: the safest way to understand generation drift is to diff this file against `smu14_driver_if_v14_0_0.h`; most structure is shared, but accelerator naming and telemetry semantics moved.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu15_driver_if_v15_0_8.h`
- Purpose: focused SMU15.0.8 auxiliary ABI for I2C transactions, MCA bank dumping, AVFS debug tables, and thermal interrupt bit definitions.
- Important symbols/config: `SwI2cRequestExternal_t`; `MCA_BANK_OFFSET_e`; error code enums `ERR_CODE_e` and `GC_ERROR_CODE_e`; `AvfsDebugTableMid_t`, `AvfsDebugTableAid_t`, `AvfsDebugTableXcd_t`; IH interrupt constants and `ClearMcaOnRead_*` flags.
- Dependencies: expects external message definitions to use these payloads and offsets; reuses standard integer types only.
- Integration role: supplements the main driver interface with service/debug-oriented payloads for memory-controller error inspection and voltage/frequency characterization.
- Risks: comments describe 64-bit register access as paired 32-bit reads; callers must construct offsets exactly. Some enum aliases intentionally share values (`MP5_CODE_SMN_SLVERR = CODE_SMN_SLVERR`), so code should not assume separate namespaces.
- Study notes: this file is mostly operational tooling ABI, not policy tables. Start with the comment above `MCA_BANK_OFFSET_e`; it explains the intended host protocol.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_0_7_ppsmc.h`
- Purpose: SMU v11.0.7 PPSMC message-number map and response codes.
- Important symbols/config: response codes `PPSMC_Result_*`; command IDs covering feature masks, table transfer, BACO/D3, DPM min/max frequency control, power gating, AC/DC notifications, BTC, platform settings, and reset paths. `PPSMC_Message_Count` is `0x5E`.
- Dependencies: pairs with separate driver-interface/table headers; alone it only defines numeric protocol constants.
- Integration role: driver sends these message IDs through the SMU mailbox; table IDs/structs from other headers are payloads referenced by `TransferTable*` and related commands.
- Risks: numeric values are firmware ABI. Some numbering gaps and late-added commands (`0x56`, `0x57`, `0x5D`) imply historic expansion; a wrong message table for the ASIC would silently misroute commands.
- Study notes: group commands by function rather than raw order: setup/table transfer, BACO/D3, DPM, power gating, reset, AC/DC/BTC, misc platform knobs.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_0_ppsmc.h`
- Purpose: baseline SMU v11.0 PPSMC mailbox definitions.
- Important symbols/config: same standard response codes; command set includes `UseBackupPPTable`, `SetMinDeepSleepDcefclk`, `PrepareMp1ForReset/Shutdown`, debug-data messages, dummy pstate change control, and `PPSMC_GET_AVFS_CURVE` / `PPSMC_GET_OVERDRIVE_CURVE` for `GetVoltageByDpmOverdrive`.
- Dependencies: typedefs `PPSMC_Result` and `PPSMC_Msg` are provided here; otherwise it depends on external table/layout headers.
- Integration role: older v11 host/firmware command ABI, richer in debug and PPTable-management commands than some later narrowed interfaces.
- Risks: naming differs from v11.0.7 (`GetEnabledSmuFeatures*` vs `GetRunningSmuFeatures*`, `RunBtc` vs `RunDcBtc`), so code cannot normalize across v11 subversions casually.
- Study notes: the presence of backup PPTable and explicit shutdown/reset prep suggests earlier firmware exposed more lifecycle control directly over PPSMC.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_5_pmfw.h`
- Purpose: PMFW-side feature bitmap and scratch-register status layout for SMU v11.5.
- Important symbols/config: includes `smu11_driver_if_vangogh.h`; `FEATURE_*_BIT` defines 60 firmware features; `FwStatus_t` packs multiple MP1 scratch registers into C bitfields, exposing handler IDs, GFX/GFXOFF state, low-power state flags, and job handler state.
- Dependencies: explicit dependency on `smu11_driver_if_vangogh.h`; `#pragma pack(push, 1)` indicates wire/register-layout sensitivity.
- Integration role: lets driver/firmware shared code interpret PMFW feature masks and scratch register contents consistently for Van Gogh-class parts.
- Risks: C bitfield layout is compiler-sensitive in general, though kernel builds assume stable ABI here; any user-space reuse would be risky. `ENABLE_DEBUG_FEATURES` changes compilation environment if consumed elsewhere.
- Study notes: this is not a command table; it is status/feature metadata. The comments mapping fields to `MP1_EXT_SCRATCH*` registers are the main value.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_5_ppsmc.h`
- Purpose: PPSMC command map for SMU v11.5/Van Gogh.
- Important symbols/config: commands are more APU-centric: ISP tile power up/down, VCN/JPEG/CVIP power control, soft/hard min clock requests, power/thermal/current/voltage query messages, average time constant tuning, DRAM logging, DF pstate control, active WGP request/query, fast/slow PPT, and GFXOFF stats.
- Dependencies: numeric mailbox ABI only; intended to pair with v11.5 PMFW and driver-interface data tables.
- Integration role: operational control plane for runtime PM and telemetry queries on this generation.
- Risks: command IDs are densely packed and include renamed or repurposed slots (`spare1`, `spare2`). Some commands are query-style and some setters with MHz or percentage arguments; misuse would be hard to diagnose from this file alone.
- Study notes: the table shows how APU firmware exposes far more direct telemetry query commands than dGPU-oriented v11/v13 interfaces.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_8_pmfw.h`
- Purpose: PMFW feature map and scratch-status layout for SMU v11.8.
- Important symbols/config: 64 feature bits with paired `FEATURE_*_MASK` helpers; `FwStatus_t` exposes current/target DPM levels for multiple clocks plus `FeatureStatus[NUM_FEATURES / 32]`.
- Dependencies: packed bitfield struct, standard integer types only.
- Integration role: firmware status contract for reading current/target levels and enabled features, likely for server/HPC-style parts.
- Risks: mask macros use plain `1 << bit`, which is only safe for low bits here because masks are only defined for selected bits <32; extending that pattern above bit 31 would break.
- Study notes: this header is unusually register-state-oriented. `FeatureStatus` provides a more direct runtime feature snapshot than earlier scratch layouts.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_8_ppsmc.h`
- Purpose: SMU v11.8 mailbox message definitions.
- Important symbols/config: command set is narrower and performance-focused: driver table addresses, core/GFX clock requests/queries, telemetry start/stop/clear, core enable mask, CAC weight operations, soft min/max CCLK, force/unforce GFX freq/VID, and feature query.
- Dependencies: depends on separate table-layout headers for transferred payloads.
- Integration role: low-level host control protocol for v11.8 firmware, especially around clock arbitration and telemetry.
- Risks: many reserved slots (`Rsvd1/2/3`) indicate fixed numbering with unavailable commands; do not compact or renumber in consumer code.
- Study notes: compare with v11.5 to see the shift from multimedia/APU controls toward server-like clock and power experiments.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v12_0_ppsmc.h`
- Purpose: PPSMC definitions for SMU v12.0.
- Important symbols/config: commands span GFX/ISP/VCN/SDMA power control, custom policy, power-limit query, overdrive by freq/VID, MMHUB/ATHUB gating, GPU state changes, JPEG soft min, and clock min/max requests. `eGpuChangeState_*` enum provides argument values.
- Dependencies: mailbox constants only.
- Integration role: transition-era interface with both display/media knobs and explicit force-power-down/driver-reset paths.
- Risks: several comments mark commands “Moved to VBIOS” or “Not supported”; host code must not assume declared commands are valid on the runtime firmware path.
- Study notes: the comments are important evidence of responsibility shifts from driver PMFW interface to VBIOS.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_0_ppsmc.h`
- Purpose: dGPU-style SMU v13.0.0 PPSMC protocol with both runtime and debug-SMC message namespaces.
- Important symbols/config: standard feature-mask and table-transfer commands; BACO/D3 control; DPM controls; STB-to-DRAM logging; GFX DCS allow/disallow; UMSCH power control; memory retirement flags; IH host interrupt allow; `DEBUGSMC_MSG_*` secondary namespace.
- Dependencies: intended to work with table-layout headers like the large v13 driver-if files, though not included here.
- Integration role: control-plane ABI for modern RDNA-style PMFW including debugging/log dump flows and memory-retirement management.
- Risks: two command namespaces (`PPSMC_MSG_*` and `DEBUGSMC_MSG_*`) coexist; consumers must send them to the correct mailbox path. There are skipped IDs and late-added IDs up to `0x51`.
- Study notes: this file is a good baseline for later v13.0.7/v14.0.2 message evolution because the structure is already close.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_12_pmfw.h`
- Purpose: large PMFW-side metrics/feature/schema header for SMU v13.0.12, aimed at multi-die/server-class GPUs.
- Important symbols/config: many cardinality constants; `FEATURE_LIST_e`; temperature and power index enums; `MetricsTable_t`, `SystemMetricsTable_t`, `VfMetricsTable_t`, `StaticMetricsTable_t`; FRU strings via `FRUProductInfo_t`; metrics version macros `0x15` and `0x1`.
- Dependencies: standalone, with packed/aligned struct attributes instead of includes.
- Integration role: defines host-readable runtime telemetry, system telemetry, VF telemetry, and static asset identity data for advanced devices.
- Risks: versioned metrics tables are explicit ABI. Several arrays are large and index-heavy (`JpegBusy[40]`, per-XCD arrays, temperature slot enums); consumers must key off version macros rather than hardcoding offsets. Packed/aligned attributes mean padding is intentional.
- Study notes: start with the enums for temp/power slot meaning, then map them to the metrics tables. `StaticMetricsTable_t` is effectively inventory/limits metadata; `MetricsTable_t` is live telemetry.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_12_ppsmc.h`
- Purpose: SMU v13.0.12 mailbox map for server/HPC parts with heavy telemetry, MCA, RAS, and throttling-policy support.
- Important symbols/config: commands for metrics/ECC tables, DFCstate, GMI power-down hysteresis/control, GFXOFF entry/exit, determinism mode, STB logging, MCA count/dump, PLPD selection, PM log sampling, phase detect tuning, bad-page and RAS queries, timestamps, static/system metrics, fast PPT. Also reset/throttling/thermal mode constants and `typedef` aliases for result/message types.
- Dependencies: uses table structs from the paired PMFW header and auxiliary headers like v15.0.8-style MCA payloads conceptually, but none are included directly.
- Integration role: operational ABI for diagnostics and management, far beyond simple clock control.
- Risks: sparse numbering with absent values means generation-specific firmware dispatch table must match exactly. Several commands return tables whose schema version must be checked separately.
- Study notes: this is one of the most management-heavy PPSMC headers. Group study into telemetry, RAS/MCA, throttling policy, and reset/recovery.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_1_pmfw.h`
- Purpose: PMFW feature map and scratch-register layout for SMU v13.0.1.
- Important symbols/config: includes `smu13_driver_if_yellow_carp.h`; 61 `FEATURE_*_BIT` values; `FwStatus_t` exposes GFXOFF, CPU/VDDOFF/whisper/Z-state/D-state state plus pending PMI/reset/PC6 conditions.
- Dependencies: explicit dependency on Yellow Carp driver-if header; packed bitfield layout.
- Integration role: shared state description for firmware/driver coordination on this APU generation.
- Risks: comments note reordered semantics (`FEATURE_DF_LIGHT_CSTATE`), so feature-bit reuse across close generations is unsafe. Bitfield interpretation depends on exact compiler/kernel conventions.
- Study notes: compare against v11.5 and v13.0.4 PMFW headers; the same conceptual scratch registers accumulate more power-state flags over time.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_1_ppsmc.h`
- Purpose: documented PPSMC command set for SMU v13.0.1/Yellow Carp.
- Important symbols/config: Doxygen-style comments for each command; commands cover GFXOFF, VCN/JPEG, GFX force power down, driver table transfer, mode-2 reset, SOC/FCLK/VCN min/max, Z-states allow/disallow, and active WGP request/query. `Mode_Reset_e` enumerates reset arguments.
- Dependencies: mailbox-only header.
- Integration role: readable host control contract; more documentation-heavy than most peer headers.
- Risks: comments mark `ActiveProcessNotify` deprecated and define only a compact command set, so reusing later-generation assumptions will fail. `PPSMC_MSG_SPARE` occupies `0x16`.
- Study notes: this is the easiest PPSMC header to read because nearly every command is described inline; useful as a semantic anchor for less-documented variants.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_4_pmfw.h`
- Purpose: PMFW feature/scratch layout for SMU v13.0.4 with ISP/IPU and DVO additions.
- Important symbols/config: includes `smu13_driver_if_v13_0_4.h`; 59 feature bits including `FEATURE_IPU_DPM_BIT`, `FEATURE_DVO_BIT`, `FEATURE_DS_IPUCLK_BIT`; `FwStatus_t` similar to v13.0.1 with a full 32-bit `P2JobHandler`.
- Dependencies: explicit include of the v13.0.4 driver-if header.
- Integration role: feature bitmap and live state decoder for the matching PMFW.
- Risks: comments indicate temporary semantic substitutions (`FEATURE_DVO_BIT` replacing former `RSMU_LOW_POWER` slot). Cross-generation feature-bit names are not stable.
- Study notes: look at changed feature slots rather than the repeated scratch layout; the meaningful evolution is in the feature catalog.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_4_ppsmc.h`
- Purpose: SMU v13.0.4 PPSMC interface with expanded ISP/UMSCH controls.
- Important symbols/config: documented command IDs; adds `EnableGfxImu`, ISP tile power/clock messages, UMSCH power control, and MMHUB stutter toggles. `ZStates_e` encodes allowed Z8/Z9 levels.
- Dependencies: mailbox-only header.
- Integration role: runtime control ABI for multimedia-heavy APU paths where ISP and UMSCH are first-class PM objects.
- Risks: several “reserved” or “spare” slots remain ABI-stable holes. The header uses two prefixes, `PPSMC_MSG_*` and `PPSMC_Message_*`, for adjacent commands, which is easy to mishandle in grep-based tooling.
- Study notes: use the Doxygen comments; they capture meaning better than raw names. The introduction of `ZStates_e` is notable for explicit policy arguments.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_5_pmfw.h`
- Purpose: PMFW feature map and scratch status for SMU v13.0.5.
- Important symbols/config: includes `smu13_driver_if_v13_0_5.h`; 50 feature bits with strong emphasis on deep-sleep, PCC, GMI/XGMI, VDDOFF, GFXOFF; `FwStatus_t` reports current/target clock levels plus ULV/S0i2/whisper/GfxOn and feature-status bitmap.
- Dependencies: explicit include of the corresponding driver-if header.
- Integration role: status decoder for an interface that looks more clock-domain-centric than the APU PMFW headers.
- Risks: `FeatureStatus[NUM_FEATURES / 32]` uses integer division, yielding one 32-bit word for 50 features only if the intent is partial coverage; if consumers expected two words, this would be a trap. The file itself does not clarify.
- Study notes: unlike other PMFW scratch structs, this one mixes DPM levels with a feature bitmap and a SMN register address field, suggesting more debug/service use.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_5_ppsmc.h`
- Purpose: compact PPSMC map for SMU v13.0.5.
- Important symbols/config: only 27 commands: GFXOFF enable/disable/allow/disallow, VCN/JPEG power, table transfer, driver reset, soft min/max GFX/VCN, feature query, driver-if version, and unload prep.
- Dependencies: mailbox constants only.
- Integration role: stripped-down host control plane compared with v13.0.4/v13.0.12, likely for a device with less exposed PMFW functionality.
- Risks: command numbering starts at decimal literals without hex formatting, but values are the same kind of ABI constants. Sparse functionality means generic PMFW control code must gate features per generation.
- Study notes: the small surface area is the headline; compare it against v13.0.4 to see how much generation-specific pruning happened.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_6_pmfw.h`
- Purpose: metrics and feature definitions for SMU v13.0.6-class server/HPC devices, including multiple metrics table variants.
- Important symbols/config: `FEATURE_LIST_e`; `PCIE_LINK_SPEED_INDEX_TABLE_e`; `GFX_GUARDBAND_e`; `SMU_METRICS_TABLE_VERSION 0x11`; three metrics structs `MetricsTableV0_t`, `MetricsTableV1_t`, `MetricsTableV2_t`; `VfMetricsTable_t`; `StaticMetricsTable_t`.
- Dependencies: standalone, using packed/aligned attributes.
- Integration role: telemetry schema for several related ASIC families; variant-specific structs capture dGPU/APU and later v13.0.12 differences.
- Risks: same header serves multiple wire layouts, so the version/variant decision cannot be inferred from type names alone. Arrays differ materially between V0/V1/V2; host parsers must bind the exact table version before casting.
- Study notes: read from oldest to newest variant and note which fields disappear or move. This header is mainly about metrics ABI evolution, not PM control.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_6_ppsmc.h`
- Purpose: SMU v13.0.6 mailbox definitions for telemetry-heavy/server parts.
- Important symbols/config: near-match to v13.0.12 PPSMC but shorter: metrics/ECC retrieval, I2C transaction request, GMI/DFCstate controls, determinism, MCA dump, PLPD selection, throttling policy, reset SDMA, static metrics, reset VCN, plus reset/throttling/CTF/PLPD helper constants.
- Dependencies: pairs with v13.0.6 PMFW metrics tables.
- Integration role: management/control mailbox for datacenter-oriented PMFW.
- Risks: numbering leaves holes and later command additions (`0x59`, `0x5B`) without filling all earlier ranges; code should never assume contiguous command IDs.
- Study notes: easiest way to study is diff against `smu_v13_0_12_ppsmc.h`; v13.0.12 is effectively an expanded successor.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_7_ppsmc.h`
- Purpose: SMU v13.0.7 dGPU-style PPSMC command table.
- Important symbols/config: very close to v13.0.0, including feature-mask control, BACO/D3, DPM min/max, DRAM log, GFXOFF, AC/DC/BTC, STB logging, GFX DCS, UMSCH, VFFLR, bad-page retirement, priority delta gain, IH host interrupt, and `EnableUCLKShadow`.
- Dependencies: mailbox constants only.
- Integration role: incremental message-map update for a close v13 family member.
- Risks: it omits some IDs present in v13.0.0 (`GetDebugData`, `DALNotPresent`, `Mode2Reset`) while keeping the overall structure. That makes “same as v13.0.0 plus minor tweaks” an unsafe assumption.
- Study notes: good file for spotting message stability across close ASIC revisions; most core control IDs remain unchanged.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v14_0_0_pmfw.h`
- Purpose: PMFW feature map, firmware header/footer structs, and scratch-register layouts for SMU v14.0.x.
- Important symbols/config: includes `smu14_driver_if_v14_0_0.h`; 63 feature bits; `SMU_Firmware_Header` and `SMU14_Firmware_Footer`; `FwStatus_t` and `FwStatus_t_v14_0_1` for two scratch-layout variants.
- Dependencies: explicit dependency on SMU14 driver-if header; packed bitfield/register layout.
- Integration role: bridges firmware image metadata, feature enablement, and live scratch-register decoding for SMU14 PMFW.
- Risks: comments explicitly note per-subversion meaning changes (`FEATURE_RESERVED1_BIT`, `FEATURE_GFX_DEM_BIT`, `FEATURE_PCC_BIT` differ between v14_0_0 and v14_0_1). `FwStatus_t_v14_0_1` is not layout-compatible with `FwStatus_t`.
- Study notes: this header is version-fragile even within v14.0.x. Treat subversion selection as part of the ABI, not a minor detail.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v14_0_0_ppsmc.h`
- Purpose: documented PPSMC map for SMU v14.0.0.
- Important symbols/config: split VCN0/VCN1 and JPEG0/JPEG1 messages; ISP tile and UMSCH control; VPE power/DPM messages; LSDMA toggles; MALL control/state; Z-state policy enum and mode-reset enum.
- Dependencies: mailbox-only header.
- Integration role: runtime PM/control protocol for SMU14 APU-style firmware with more decomposed media blocks.
- Risks: some command names are placeholders (`spare_0x17`, `spare_0x18`, `spare_0x20`) yet their numeric slots remain fixed. Tooling based on semantic command-name patterns will miss those.
- Study notes: compared with v13.0.4, the main evolution is finer media-block granularity and new memory-system controls (`MALL*`).

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v14_0_2_ppsmc.h`
- Purpose: SMU v14.0.2 dGPU-style mailbox definition, close to v13.x but extended.
- Important symbols/config: feature mask and table transfer commands; BACO/D3; DPM; GFXOFF/VCN/JPEG; STB/OBM logging; profiling mode; GFX DCS; UMSCH; VFFLR; shadow DPM; mode3 reset; address-passing shortcuts (`SetDriverDramAddr`, `*WithAddr` transfers); voltage query and policy update.
- Dependencies: mailbox constants only.
- Integration role: mature PMFW control surface for later v14 dGPU firmware with improved profiling/logging and transfer conveniences.
- Risks: comments mark several older commands as removable, but they still occupy ABI slots. New combined-address transfer commands coexist with old high/low address setup, so callers must choose the correct path per firmware support.
- Study notes: the big change from v13 dGPU headers is expansion around tracing/profiling and richer transfer helpers.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v15_0_0_pmfw.h`
- Purpose: SMU15 PMFW feature bitmap, firmware image metadata structs, and scratch-register layout.
- Important symbols/config: includes `smu15_driver_if_v15_0_0.h`; 64 feature bits including `FEATURE_NPU_DPM_BIT`, `FEATURE_DS_DACCCLK_BIT`, `FEATURE_DACCCLK_DPM_BIT`, `FEATURE_MMHUB_PG_BIT`; `SMU_Firmware_Header`, `SMU_Firmware_Footer`; `FwStatus_t` adds `Ccx2CpuOff`, `DcnIps2Status`, and third PC6-exit pending bit.
- Dependencies: explicit dependency on the SMU15 driver-if header; packed bitfield/register layout.
- Integration role: status/feature/image ABI for the newest PMFW generation in this subset.
- Risks: close visual similarity to SMU14 can hide meaningful additions around NPU and extra CCX state. Bitfield consumers must match this exact generation because field packing changed again.
- Study notes: the scratch layout shows scaling to more CPU complexes and new DCN/NPU-related power state tracking.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v15_0_0_ppsmc.h`
- Purpose: documented PPSMC command map for SMU15.0.0.
- Important symbols/config: compact APU-style command set with VCN/JPEG/UMSCH/VPE/LSDMA control, GFX soft min/max, FCLK/SOCCLK/VCN/VPE soft mins/maxes, GFXOFF allow/disallow, SmartShift status query, unload prep, and table transfers. Includes `Mode_Reset_e` and `ZStates_e`.
- Dependencies: mailbox constants only.
- Integration role: primary host control plane for SMU15 PMFW.
- Risks: unlike older headers, there are no explicit driver-dram-address commands here; table transfer likely depends on state established elsewhere. Consumers ported from v14 will need to account for that reduced surface. The interface is strongly generation-specific despite familiar command names.
- Study notes: this header shows a deliberate narrowing/simplification versus v14.0.0 PPSMC while keeping the same documented style.
