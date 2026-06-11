# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu14_driver_if_v14_0.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu14_driver_if_v14_0.h`
- Purpose: master SMU14 driver/firmware ABI header for dGPU power management. It defines PPTable layout, feature bits, telemetry/metrics tables, OverDrive payloads, I2C request formats, and table-transfer IDs used through SMU messages.
- Important symbols/config: `PPTABLE_VERSION 0x1B`; many DPM level constants; `FEATURE_*_BIT` map 64 firmware features; `TABLE_*` IDs define transfer-table selectors; `PPTable_t` aggregates `PFE_Settings_t`, `SkuTable_t`, `CustomSkuTable_t`, `BoardTable_t`; `SmuMetrics_t`, `DriverInfoTable_t`, `OverDriveTable_t`, `SwI2cRequestExternal_t` are key host-visible payloads.
- Dependencies: relies on fixed-width integer typedefs and shared SMU message transport elsewhere; internal struct coupling is extensive (`SkuTable_t` embeds `DpmDescriptor_t`, `BootValues_t`, `MsgLimits_t`, `OverDriveLimits_t`, AVFS helper structs, etc.).
- Integration role: this is the binary contract for DRAM<->SMU table exchange. Driver code that issues `TransferTable*`, reads metrics, configures OverDrive, or builds board/SKU tables must match these layouts exactly.
- Risks: extremely ABI-sensitive. Comments explicitly require bumping `PPTABLE_VERSION` when `SkuTable_t` or `BoardTable_t` changes; many fields encode IEEE floats inside integer storage; multiple “SMU internal use/MMHubPadding” regions must not be repurposed; bitmask macros sometimes use `1 << bit` and sometimes `1ULL << bit`, so width assumptions matter.
- Study notes: read top-down as layers: feature bits and enums, transport/helper structs, policy tables (`PFE_Settings_t`, `SkuTable_t`, `BoardTable_t`), then runtime tables (`DriverSmuConfig*`, `DriverInfoTable_t`, `SmuMetrics_t`, `Watermarks*`, `AvfsDebug*`). The header is effectively the schema for all SMU14 table traffic.
