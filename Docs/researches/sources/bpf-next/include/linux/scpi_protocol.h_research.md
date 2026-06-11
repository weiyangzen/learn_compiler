# Research: sources/bpf-next/include/linux/scpi_protocol.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/scpi_protocol.h`
- Purpose: older SCPI protocol client header, exposing a simpler global ops table for clocks, DVFS, sensors, and power state management.
- Important symbols/configuration: `struct scpi_ops` is the central ABI; `get_scpi_ops()` returns the singleton provider when `CONFIG_ARM_SCPI_PROTOCOL` is reachable, otherwise `NULL`. Data structs are compact wire-adjacent carriers like `scpi_opp`, `scpi_dvfs_info`, and packed `scpi_sensor_info`.
- Dependencies/integration/risk/study notes: integration is global-function-table based instead of SCMI’s per-device/per-protocol handle model, which suggests tighter coupling and less per-instance flexibility. Risks are sparse type safety, implicit lifetime of returned `scpi_dvfs_info *`, and packed layout assumptions. Study as a contrast with SCMI: SCPI exposes fewer abstractions and less explicit protocol partitioning.
