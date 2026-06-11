# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_4.h

Source group: `group-001599-4f47cfb7e9cc`
Grouped report: `Docs/researches/groups/group-001599-4f47cfb7e9cc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_4.h`
- Lightweight APU-oriented SMU13.0.4 interface focused on watermarks, custom DPM settings, enabled clock tables, runtime metrics, PMF limits, and ISP tile power-state selection.
- Important symbols: `SMU13_0_4_DRIVER_IF_VERSION`; `Watermarks_t`; `CustomDpmSettings_t`; `DpmClocks_t` with `DfPstateTable_t`; `SmuMetrics_t`; `PmfInfo_t`; ISP `TILE_*` enums/masks; `TABLE_*` IDs including `TABLE_INFRASTRUCTURE_LIMITS`.
- Dependencies/integration: comments identify BIOS, DAL/VBIOS, driver, PMF, and tool consumers. `TABLE_SMU_METRICS` is explicitly shared by driver and PMF, and `TABLE_DPMCLOCKS` by driver and VBIOS.
- Risks: no PP table exists here, so consumers must not assume the richer discrete-GPU contract. Structs are un-packed and rely on natural C layout. Metrics blend instantaneous and filtered/averaged values, so callers need to know semantic differences.
- Study notes: compared with `yellow_carp`, this file adds richer averaged telemetry (`MetricsCounter`, average DRAM and core residency fields) and a separate `PmfInfo_t` table.
