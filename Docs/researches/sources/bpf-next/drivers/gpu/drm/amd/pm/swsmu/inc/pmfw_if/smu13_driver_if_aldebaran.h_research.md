# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_aldebaran.h

Source group: `group-001599-4f47cfb7e9cc`
Grouped report: `Docs/researches/groups/group-001599-4f47cfb7e9cc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_aldebaran.h`
- Large discrete/HPC GPU PMFW interface for Aldebaran, with a packed power-play table, telemetry, AVFS/debug data, ECC reporting, and I2C command transport.
- Important symbols: `SMU13_DRIVER_IF_VERSION_ALDE`; `PPTable_t` under `#pragma pack(push, 1)`; `DpmDescriptor_t`; `DriverSmuConfig_t`; `SmuMetrics_t`; `AvfsDebugTable_t`; `EccInfo_t`/`EccInfo_V2_t` and `EccInfoTable_t`; `SwI2cRequestExternal_t`. The PP table mixes user units (MHz, mV Q2, Celsius) with raw hardware encodings (`DidTable*`, `FidTable*`, startup VIDs).
- Dependencies/integration: `TABLE_*` values map transfer-table messages to concrete payload types. The driver is expected to stage these structs in memory for PMFW DMA/readback.
- Risks: raw FID/DID/VID fields are hardware-coded and easy to mis-handle; `EccInfoTable_t` uses a union of two entry layouts without an in-struct discriminator; duplicated enable/disable macros and reserved arrays make maintenance error-prone.
- Study notes: Aldebaran’s header is less display/fan oriented than client parts and more focused on startup programming, guardband tables, XGMI, telemetry, and ECC.
