# Research: sources/binutils-gdb/gdb/features/rs6000/power-linux-pmu.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/power-linux-pmu.xml`
Subset of Linux-exposed POWER8 PMU registers: `mmcr0`, `mmcr2`, `siar`, `sdar`, `sier`, all marked non-save-restore. It is Linux-specific performance-monitor state rather than general architectural core state. Study note: the comment explicitly says this is only a subset of the ISA PMU model.
