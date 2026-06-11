# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_7.h

Source group: `group-001599-4f47cfb7e9cc`
Grouped report: `Docs/researches/groups/group-001599-4f47cfb7e9cc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_7.h`
- Updated large discrete-GPU SMU13 interface, structurally very close to `v13_0_0` but with its own interface/PPTABLE versions and a few schema refinements.
- Important symbols: `SMU13_0_7_DRIVER_IF_VERSION`, `PPTABLE_VERSION`; `SkuTable_t`/`BoardTable_t` packed into `PPTable_t`; `OverDriveTable_t`; `OverDriveLimits_t`; `DriverSmuConfig_t`; `DriverInfoTable_t`; `SmuMetrics_t`; `Watermarks_t`; `AvfsDebugTable_t`; `DpmActivityMonitorCoeffInt_t`; `TABLE_*` and IH interrupt constants.
- Dependencies/integration: same broad transfer-table ecosystem as `v13_0_0`, including combo PP tables, overdrive, metrics, driver info, ECC, and Wi-Fi-band tables. Feature-control masks and D-state bits remain part of the driver/firmware control plane.
- Risks: near-duplication with `v13_0_0` makes silent divergence easy. Subtle enum/layout differences matter, for example `MEM_VENDOR_e` ordering and overdrive-limit shape (`OverDriveLimitsAdvancedMax` exists here). Packed-table and padding rules remain strict.
- Study notes: when researching behavior changes across SMU13 discrete parts, diff this header against `v13_0_0` first; most concepts are shared, but the exact binary schema is not interchangeable.
