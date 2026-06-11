# Research: sources/bpf-next/drivers/siox/Kconfig

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/siox/Kconfig`
- Purpose: configuration menu for Eckelmann SIOX bus support.
- Key symbols/config: `SIOX` enables the core; `SIOX_BUS_GPIO` enables the GPIO-backed master driver.
- Dependencies/integration: maps directly to `siox-core.o` and `siox-bus-gpio.o`.
- Risks: none in logic.
- Study notes: confirms the subsystem is split into a generic core plus a GPIO transport.
