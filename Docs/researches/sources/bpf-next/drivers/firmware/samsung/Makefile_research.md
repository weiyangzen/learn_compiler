# Research: sources/bpf-next/drivers/firmware/samsung/Makefile

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/samsung/Makefile`
- Purpose: build composition for ACPM protocol support.
- Important mapping: `acpm-protocol.o` aggregates `exynos-acpm.o`, `exynos-acpm-pmic.o`, and `exynos-acpm-dvfs.o`.
- Integration role: transport/core plus PMIC and DVFS helpers are built as one module/object, matching the single Kconfig switch.
