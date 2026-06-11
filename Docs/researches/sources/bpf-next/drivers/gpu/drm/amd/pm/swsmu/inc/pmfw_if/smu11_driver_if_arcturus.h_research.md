# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu11_driver_if_arcturus.h

Source group: `group-001598-d582487c5543`
Grouped report: `Docs/researches/groups/group-001598-d582487c5543_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu11_driver_if_arcturus.h`
- Large binary interface definition for Arcturus SMU11 tables: it describes firmware feature bits, PPTable layout, driver config table, metrics, AVFS/debug tables, I2C request tables, workload bits, and firmware table IDs used for `TransferTable*` operations.
- Important structures are `PPTable_t`, `DriverSmuConfig_t`, `SmuMetrics_t`, `AvfsDebugTable_t`, `AvfsFuseOverride_t`, `DpmActivityMonitorCoeffInt_t`, and `SwI2cRequest_t`; important configuration symbols include `FEATURE_*_BIT`, `WORKLOAD_PPLIB_*`, `TABLE_*`, DPM level counts, and many unit/Q-format comments embedded in fields.
- Dependencies are the backend SMU implementation and the generic table transport in `amdgpu_smu.c`: generic code allocates/stages tables, while backend code interprets these exact packed layouts when reading/writing firmware tables.
- Integration role is firmware-facing ABI, not policy logic: fields here back generic features such as power limits, thermal thresholds, fan control, XGMI state, AVFS/BTC calibration, bad-page/I2C support, and metrics retrieval.
- Main risks are layout and unit sensitivity: the file is full of packed structs, reserved/MMHubPadding fields, fixed array sizes, and Q-format volt/frequency coefficients; it should be studied section-by-section from `PPTable_t` headings rather than as a flat struct.
