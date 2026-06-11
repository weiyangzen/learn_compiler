# Research: sources/bpf-next/drivers/regulator/dbx500-prcmu.h

Source group: `group-003124-1c3f57c9e987`
Grouped report: `Docs/researches/groups/group-003124-1c3f57c9e987_research.md`

## `sources/bpf-next/drivers/regulator/dbx500-prcmu.h`
- Purpose: shared declaration header for the DBX500 PRCMU regulator helpers and regulator metadata.
- Important symbols: `struct dbx500_regulator_info` combines `regulator_desc` with software state, EPOD ID, RAM-retention flag, and `exclude_from_power_state`; prototypes for power-state helpers and optional debug helpers.
- Dependencies: regulator core types and `platform_device`.
- Integration role: used by both `db8500-prcmu.c` and `dbx500-prcmu.c` to keep driver-private state layout consistent.
- Risks/study notes: the struct is both descriptor storage and mutable runtime state, so it is used as static global storage in `db8500-prcmu.c` rather than per-instance allocations.
