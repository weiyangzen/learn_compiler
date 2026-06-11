# Research: sources/bpf-next/drivers/input/misc/Kconfig

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/misc/Kconfig`
Kconfig menu for miscellaneous input drivers. For this subset it is the build-time entry point for the Marvell onkey drivers (`INPUT_88PM860X_ONKEY`, `INPUT_88PM80X_ONKEY`, `INPUT_88PM886_ONKEY`) plus many unrelated misc-input and haptics options, expressing parent-MFD or bus dependencies and expected module names. Integration-wise, this is the source of which objects in `drivers/input/misc/Makefile` get compiled.
