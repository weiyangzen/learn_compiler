# Research: sources/bpf-next/drivers/reset/Makefile

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/Makefile`
Purpose: Build manifest for the reset subsystem.

Important symbols/configuration: Always builds `core.o` and vendor subdirectories; each `obj-$(CONFIG_RESET_...)` maps a Kconfig symbol to one concrete driver object.

Dependencies/integration: Directly mirrors `drivers/reset/Kconfig`; subdirectory ordering matters only for compilation grouping, not runtime registration.

Risks/study notes: Useful as the quickest inventory of implemented reset providers. If a driver appears in Kconfig but not here, or vice versa, it is a build bug; the visible mapping is internally consistent for the listed files.
