# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_yellow_carp.h

Source group: `group-001599-4f47cfb7e9cc`
Grouped report: `Docs/researches/groups/group-001599-4f47cfb7e9cc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_yellow_carp.h`
- Yellow Carp APU PMFW interface: a moderate-size header covering display watermarks, custom DPM settings, DPM clock tables, and runtime metrics.
- Important symbols: `SMU13_YELLOW_CARP_DRIVER_IF_VERSION`; `Watermarks_t`; `CustomDpmSettings_t`; `DpmClocks_t` with `DfPstateTable_t`; `SmuMetrics_t`; workload bits; `TABLE_*` IDs including `TABLE_INFRASTRUCTURE_LIMITS`.
- Dependencies/integration: comments identify BIOS, DAL/VBIOS, driver, and tool consumers. The same recurring table-number pattern as other APU headers means higher-level code must choose the right per-ASIC struct definition.
- Risks: no packing or size assertions; metrics use fixed positional arrays for cores and voltage/current rails; and the same table IDs as `v13_0_4` map to a different metrics schema, so header selection by ASIC generation is mandatory.
- Study notes: this looks like an earlier/leaner relative of `v13_0_4`: it has infrastructure/STAPM fields and device-state reporting, but not the later averaged-metrics expansion or PMF-specific extra table struct.
