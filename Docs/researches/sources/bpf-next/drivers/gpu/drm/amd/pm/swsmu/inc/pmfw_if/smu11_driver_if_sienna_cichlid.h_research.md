# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu11_driver_if_sienna_cichlid.h

Source group: `group-001599-4f47cfb7e9cc`
Grouped report: `Docs/researches/groups/group-001599-4f47cfb7e9cc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu11_driver_if_sienna_cichlid.h`
- Full PMFW ABI header for the SMU11 “Sienna Cichlid” family: versioning (`SMU11_DRIVER_IF_VERSION`, `PPTABLE_Sienna_Cichlid_SMU_VERSION`), feature bits, DPM level counts, table IDs, and all major transfer structs used between driver and firmware.
- Important symbols: packed `PPTable_t` and variant `PPTable_beige_goby_t`; `SmuMetrics_t` through `SmuMetrics_V4_t` plus `SmuMetricsExternal_t`; `OverDriveTable_t`; `DriverSmuConfig_t`; `Watermarks_t`; `AvfsDebugTable_t`; `AvfsFuseOverride_t`; `DpmActivityMonitorCoeffInt_t`; `EccInfoTable_t`; `SwI2cRequestExternal_t`. Many fields encode IEEE-float-in-`uint32_t`, Q2 voltages, Q8.8 tables, and explicit MHz/kHz units.
- Dependencies/integration: this file is a contract for `SMC_MSG_TransferTable*`, feature-control messages, UCLK fast-switch, and I2C command submission. External wrapper structs consistently append `MmHubPadding[8]`, implying firmware-side fixed DMA layouts.
- Risks: ABI fragility is high. The file explicitly requires version bumps on any struct change, uses `#pragma pack(push, 1)` for `PPTable_t`, contains multiple metrics versions in a union, and has a near-duplicate PP table (`PPTable_beige_goby_t`) with subtle field/reserved-size differences.
- Study notes: read this as a schema, not normal C logic. The main themes are feature gating, DPM/clock tables, AVFS/Vmin modeling, fan control, XGMI/UCLK workarounds, and board-level VR/I2C/telemetry wiring.
