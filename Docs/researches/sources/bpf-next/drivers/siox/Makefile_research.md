# Research: sources/bpf-next/drivers/siox/Makefile

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/siox/Makefile`
- Purpose: build file for the SIOX subsystem.
- Key symbols/config: `siox-core.o` under `CONFIG_SIOX`, `siox-bus-gpio.o` under `CONFIG_SIOX_BUS_GPIO`.
- Dependencies/integration: mirrors the Kconfig split between framework and bus-master implementation.
- Risks: none.
- Study notes: useful for seeing that the GPIO driver depends on the core, not vice versa.
