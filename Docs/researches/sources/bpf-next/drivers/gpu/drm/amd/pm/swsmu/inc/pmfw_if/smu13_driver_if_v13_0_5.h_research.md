# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_5.h

Source group: `group-001599-4f47cfb7e9cc`
Grouped report: `Docs/researches/groups/group-001599-4f47cfb7e9cc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_v13_0_5.h`
- Minimal SMU13.0.5 interface header exposing only the core APU surfaces: watermarks, DPM clocks, runtime metrics, and table IDs.
- Important symbols: `SMU13_0_5_DRIVER_IF_VERSION`; throttler status bits; `Watermarks_t`; `DfPstateTable_t`; compact `SmuMetrics_t`; `DpmClocks_t`; `TABLE_*` IDs. DPM level counts are all `4`, making this schema notably smaller than adjacent SMU13 APU headers.
- Dependencies/integration: table comments again show BIOS/DAL/driver/tool roles; the driver likely uses these structs for clock enumeration and metrics readback, while DAL consumes watermarks.
- Risks: this header carries very little self-description beyond comments. There are no external wrapper structs, no transfer-status macros, and no auxiliary tuning tables, so code must not assume parity with `v13_0_4` or `yellow_carp`.
- Study notes: useful as a baseline when diffing APU generations; it shows the smallest recurring ABI subset in this directory.
