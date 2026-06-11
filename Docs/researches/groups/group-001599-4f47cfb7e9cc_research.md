## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu11_driver_if_sienna_cichlid.h`
- Full PMFW ABI header for the SMU11 “Sienna Cichlid” family: versioning (`SMU11_DRIVER_IF_VERSION`, `PPTABLE_Sienna_Cichlid_SMU_VERSION`), feature bits, DPM level counts, table IDs, and all major transfer structs used between driver and firmware.
- Important symbols: packed `PPTable_t` and variant `PPTable_beige_goby_t`; `SmuMetrics_t` through `SmuMetrics_V4_t` plus `SmuMetricsExternal_t`; `OverDriveTable_t`; `DriverSmuConfig_t`; `Watermarks_t`; `AvfsDebugTable_t`; `AvfsFuseOverride_t`; `DpmActivityMonitorCoeffInt_t`; `EccInfoTable_t`; `SwI2cRequestExternal_t`. Many fields encode IEEE-float-in-`uint32_t`, Q2 voltages, Q8.8 tables, and explicit MHz/kHz units.
- Dependencies/integration: this file is a contract for `SMC_MSG_TransferTable*`, feature-control messages, UCLK fast-switch, and I2C command submission. External wrapper structs consistently append `MmHubPadding[8]`, implying firmware-side fixed DMA layouts.
- Risks: ABI fragility is high. The file explicitly requires version bumps on any struct change, uses `#pragma pack(push, 1)` for `PPTable_t`, contains multiple metrics versions in a union, and has a near-duplicate PP table (`PPTable_beige_goby_t`) with subtle field/reserved-size differences.
- Study notes: read this as a schema, not normal C logic. The main themes are feature gating, DPM/clock tables, AVFS/Vmin modeling, fan control, XGMI/UCLK workarounds, and board-level VR/I2C/telemetry wiring.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu11_driver_if_vangogh.h`
- Compact driver/firmware interface for Van Gogh-class SMU13 APUs, centered on display clocks, watermarks, custom DPM tuning, clock tables, metrics, and ISP tile power-gating masks.
- Important symbols: `SMU13_DRIVER_IF_VERSION`; `Watermarks_t`; `CustomDpmSettings_t`; `DpmClocks_t`; `SmuMetrics_legacy_t`, `SmuMetricsTable_t`, and aggregate `SmuMetrics_t`; workload bits and `TABLE_*` identifiers. `FloatInIntFormat_t` carries fixed-point-like values with an explicit fractional-bit count.
- Dependencies/integration: comments show intended callers by table (`BIOS`, `DAL through VBIOS`, driver, tools). `WM_*` and `CUSTOM_DPM_SETTING_*` enums are index contracts for table consumers.
- Risks: there is no explicit packing pragma or size assertion, so interoperability assumes identical compiler layout on both sides. Metrics exist in multiple formats, and “legacy” versus current layouts differ in core-count and residency fields.
- Study notes: this header is much smaller than the discrete-GPU PMFW headers; the main ABI surfaces are watermarks, `DpmClocks_t`, and metrics, not a monolithic PP table.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu12_driver_if.h`
- SMU12 APU interface header with the same general shape as Van Gogh, but using SMU12 versioning and a different clock/metrics schema.
- Important symbols: `SMU12_DRIVER_IF_VERSION`; `Watermarks_t`; `CustomDpmSettings_t`; `DpmClock_t` and `DpmClocks_t`; `CLOCK_IDs_e`; `SmuMetrics_t`; workload bits; `TABLE_*` values. `SmuMetrics_t` exposes a full `ClockFrequency[CLOCK_COUNT]` array instead of a smaller set of named clocks.
- Dependencies/integration: table IDs document driver/BIOS/tool ownership; `CLOCK_IDs_e` and `CUSTOM_DPM_SETTING_e` are positional contracts for external code. The header assumes standard fixed-width integer types and shared struct layout.
- Risks: units vary by field and comment (`CurrentSocketPower` is documented as `[W]`, while many related values are `[mW]` or `[mA]`), so consumer code must not generalize. No packing directives means ABI safety depends on matching compilation assumptions.
- Study notes: compared with Van Gogh, this file is more generic and clock-centric. The important distinction is that clocks are described as `(Freq, Vol)` pairs and metrics cover a broader clock ID namespace.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_aldebaran.h`
- Large discrete/HPC GPU PMFW interface for Aldebaran, with a packed power-play table, telemetry, AVFS/debug data, ECC reporting, and I2C command transport.
- Important symbols: `SMU13_DRIVER_IF_VERSION_ALDE`; `PPTable_t` under `#pragma pack(push, 1)`; `DpmDescriptor_t`; `DriverSmuConfig_t`; `SmuMetrics_t`; `AvfsDebugTable_t`; `EccInfo_t`/`EccInfo_V2_t` and `EccInfoTable_t`; `SwI2cRequestExternal_t`. The PP table mixes user units (MHz, mV Q2, Celsius) with raw hardware encodings (`DidTable*`, `FidTable*`, startup VIDs).
- Dependencies/integration: `TABLE_*` values map transfer-table messages to concrete payload types. The driver is expected to stage these structs in memory for PMFW DMA/readback.
- Risks: raw FID/DID/VID fields are hardware-coded and easy to mis-handle; `EccInfoTable_t` uses a union of two entry layouts without an in-struct discriminator; duplicated enable/disable macros and reserved arrays make maintenance error-prone.
- Study notes: Aldebaran’s header is less display/fan oriented than client parts and more focused on startup programming, guardband tables, XGMI, telemetry, and ECC.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_0.h`
- Major SMU13.0.0 discrete-GPU ABI header. It splits PP data into `SkuTable_t` and `BoardTable_t`, wrapped by packed `PPTable_t`, and defines nearly every firmware-facing table the driver can transfer.
- Important symbols: `SMU13_0_0_DRIVER_IF_VERSION`, `PPTABLE_VERSION`; extensive `FEATURE_*`, `DEBUG_OVERRIDE_*`, `FW_DSTATE_*`, `THROTTLER_*`, and `TABLE_*` constants; `SkuTable_t`, `BoardTable_t`, `OverDriveTable_t`, `OverDriveLimits_t`, `DriverSmuConfig_t`, `DriverInfoTable_t`, `SmuMetrics_t`, `Watermarks_t`, `AvfsDebugTable_t`, `DpmActivityMonitorCoeffInt_t`, `EccInfoTable_t`.
- Dependencies/integration: table IDs cover PP tables, watermarks, metrics, overdrive, I2C, driver info, ECC, and Wi-Fi-band data. Interrupt context IDs show this header also defines host-visible PMFW event encodings. `ALLOWED_FEATURE_CTRL_*` encodes which features SCPM may manipulate.
- Risks: this is a very fragile binary schema. Many fields are fixed-point or “IEEE float in integer storage”; there are many reserved/spare arrays and MMHUB padding blocks; feature masks rely on exact bit numbering; and the packed combined PP table must stay firmware-compatible across revisions.
- Study notes: the file’s structure is easiest to follow by section markers in `SkuTable_t`: power limits, Vmin/aging, DPM tables, GFX idle/DCS, UCLK/FCLK/link, fan, AVFS, boot values, message limits, overdrive limits, and advanced options.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_4.h`
- Lightweight APU-oriented SMU13.0.4 interface focused on watermarks, custom DPM settings, enabled clock tables, runtime metrics, PMF limits, and ISP tile power-state selection.
- Important symbols: `SMU13_0_4_DRIVER_IF_VERSION`; `Watermarks_t`; `CustomDpmSettings_t`; `DpmClocks_t` with `DfPstateTable_t`; `SmuMetrics_t`; `PmfInfo_t`; ISP `TILE_*` enums/masks; `TABLE_*` IDs including `TABLE_INFRASTRUCTURE_LIMITS`.
- Dependencies/integration: comments identify BIOS, DAL/VBIOS, driver, PMF, and tool consumers. `TABLE_SMU_METRICS` is explicitly shared by driver and PMF, and `TABLE_DPMCLOCKS` by driver and VBIOS.
- Risks: no PP table exists here, so consumers must not assume the richer discrete-GPU contract. Structs are un-packed and rely on natural C layout. Metrics blend instantaneous and filtered/averaged values, so callers need to know semantic differences.
- Study notes: compared with `yellow_carp`, this file adds richer averaged telemetry (`MetricsCounter`, average DRAM and core residency fields) and a separate `PmfInfo_t` table.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_5.h`
- Minimal SMU13.0.5 interface header exposing only the core APU surfaces: watermarks, DPM clocks, runtime metrics, and table IDs.
- Important symbols: `SMU13_0_5_DRIVER_IF_VERSION`; throttler status bits; `Watermarks_t`; `DfPstateTable_t`; compact `SmuMetrics_t`; `DpmClocks_t`; `TABLE_*` IDs. DPM level counts are all `4`, making this schema notably smaller than adjacent SMU13 APU headers.
- Dependencies/integration: table comments again show BIOS/DAL/driver/tool roles; the driver likely uses these structs for clock enumeration and metrics readback, while DAL consumes watermarks.
- Risks: this header carries very little self-description beyond comments. There are no external wrapper structs, no transfer-status macros, and no auxiliary tuning tables, so code must not assume parity with `v13_0_4` or `yellow_carp`.
- Study notes: useful as a baseline when diffing APU generations; it shows the smallest recurring ABI subset in this directory.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_6.h`
- Specialized SMU13.0.6 helper header, not a full PP/metrics ABI. It mainly defines software I2C transport, error-code namespaces, reduced PP clock IDs, AVFS debug-table slices, and thermal/MCA interrupt flags.
- Important symbols: `SMU13_0_6_DRIVER_IF_VERSION`; `I2cSpeed_e` with explicit unsupported legacy modes; `ERR_CODE_e`; `GC_ERROR_CODE_e`; `SwI2cRequestExternal_t`; `PPCLK_e`; `AvfsDebugTableAid_t`; `AvfsDebugTableXcd_t`; IH thermal interrupt constants and MCA clear flags.
- Dependencies/integration: comments reference `SMC_MSG_TransferTable*`, but the table ID macros are commented out here, implying this header supplements another contract rather than standing alone. Error enums appear to map directly to hardware/MCA sources.
- Risks: partial scope is the main hazard. Consumers that treat this like the other full `smu13_driver_if_*` headers will miss critical table definitions. Enum values are effectively ABI with hardware error routing, so renumbering would be dangerous.
- Study notes: the split AVFS tables (`Aid` vs `Xcd`) and expanded error taxonomy suggest this header supports chiplet/accelerator-class diagnostics more than general client power management.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_7.h`
- Updated large discrete-GPU SMU13 interface, structurally very close to `v13_0_0` but with its own interface/PPTABLE versions and a few schema refinements.
- Important symbols: `SMU13_0_7_DRIVER_IF_VERSION`, `PPTABLE_VERSION`; `SkuTable_t`/`BoardTable_t` packed into `PPTable_t`; `OverDriveTable_t`; `OverDriveLimits_t`; `DriverSmuConfig_t`; `DriverInfoTable_t`; `SmuMetrics_t`; `Watermarks_t`; `AvfsDebugTable_t`; `DpmActivityMonitorCoeffInt_t`; `TABLE_*` and IH interrupt constants.
- Dependencies/integration: same broad transfer-table ecosystem as `v13_0_0`, including combo PP tables, overdrive, metrics, driver info, ECC, and Wi-Fi-band tables. Feature-control masks and D-state bits remain part of the driver/firmware control plane.
- Risks: near-duplication with `v13_0_0` makes silent divergence easy. Subtle enum/layout differences matter, for example `MEM_VENDOR_e` ordering and overdrive-limit shape (`OverDriveLimitsAdvancedMax` exists here). Packed-table and padding rules remain strict.
- Study notes: when researching behavior changes across SMU13 discrete parts, diff this header against `v13_0_0` first; most concepts are shared, but the exact binary schema is not interchangeable.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_yellow_carp.h`
- Yellow Carp APU PMFW interface: a moderate-size header covering display watermarks, custom DPM settings, DPM clock tables, and runtime metrics.
- Important symbols: `SMU13_YELLOW_CARP_DRIVER_IF_VERSION`; `Watermarks_t`; `CustomDpmSettings_t`; `DpmClocks_t` with `DfPstateTable_t`; `SmuMetrics_t`; workload bits; `TABLE_*` IDs including `TABLE_INFRASTRUCTURE_LIMITS`.
- Dependencies/integration: comments identify BIOS, DAL/VBIOS, driver, and tool consumers. The same recurring table-number pattern as other APU headers means higher-level code must choose the right per-ASIC struct definition.
- Risks: no packing or size assertions; metrics use fixed positional arrays for cores and voltage/current rails; and the same table IDs as `v13_0_4` map to a different metrics schema, so header selection by ASIC generation is mandatory.
- Study notes: this looks like an earlier/leaner relative of `v13_0_4`: it has infrastructure/STAPM fields and device-state reporting, but not the later averaged-metrics expansion or PMF-specific extra table struct.
