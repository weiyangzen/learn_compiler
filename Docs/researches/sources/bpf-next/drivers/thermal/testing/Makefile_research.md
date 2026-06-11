# Research: sources/bpf-next/drivers/thermal/testing/Makefile

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/testing/Makefile`
- Purpose: build glue for the thermal core testing facility.
- Important symbols/config: `obj-$(CONFIG_THERMAL_CORE_TESTING) += thermal-testing.o` and composite object list `thermal-testing-y := command.o zone.o`.
- Dependencies: Kconfig symbol `CONFIG_THERMAL_CORE_TESTING`.
- Integration role: packages the debugfs command parser and zone-template engine into one optional module/object.
- Risks: none in logic; behavior is entirely controlled by whether the config symbol is enabled.
- Study notes: useful entry point for locating the test facility’s implementation split.
