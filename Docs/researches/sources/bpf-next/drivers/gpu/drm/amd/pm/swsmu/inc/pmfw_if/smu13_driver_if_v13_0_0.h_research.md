# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_0.h

Source group: `group-001599-4f47cfb7e9cc`
Grouped report: `Docs/researches/groups/group-001599-4f47cfb7e9cc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_0.h`
- Major SMU13.0.0 discrete-GPU ABI header. It splits PP data into `SkuTable_t` and `BoardTable_t`, wrapped by packed `PPTable_t`, and defines nearly every firmware-facing table the driver can transfer.
- Important symbols: `SMU13_0_0_DRIVER_IF_VERSION`, `PPTABLE_VERSION`; extensive `FEATURE_*`, `DEBUG_OVERRIDE_*`, `FW_DSTATE_*`, `THROTTLER_*`, and `TABLE_*` constants; `SkuTable_t`, `BoardTable_t`, `OverDriveTable_t`, `OverDriveLimits_t`, `DriverSmuConfig_t`, `DriverInfoTable_t`, `SmuMetrics_t`, `Watermarks_t`, `AvfsDebugTable_t`, `DpmActivityMonitorCoeffInt_t`, `EccInfoTable_t`.
- Dependencies/integration: table IDs cover PP tables, watermarks, metrics, overdrive, I2C, driver info, ECC, and Wi-Fi-band data. Interrupt context IDs show this header also defines host-visible PMFW event encodings. `ALLOWED_FEATURE_CTRL_*` encodes which features SCPM may manipulate.
- Risks: this is a very fragile binary schema. Many fields are fixed-point or “IEEE float in integer storage”; there are many reserved/spare arrays and MMHUB padding blocks; feature masks rely on exact bit numbering; and the packed combined PP table must stay firmware-compatible across revisions.
- Study notes: the file’s structure is easiest to follow by section markers in `SkuTable_t`: power limits, Vmin/aging, DPM tables, GFX idle/DCS, UCLK/FCLK/link, fan, AVFS, boot values, message limits, overdrive limits, and advanced options.
