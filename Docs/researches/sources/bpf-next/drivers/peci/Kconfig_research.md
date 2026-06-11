# Research: sources/bpf-next/drivers/peci/Kconfig

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/peci/Kconfig`
Top-level Kconfig for PECI support. It defines `PECI` and `PECI_CPU`, with `PECI_CPU` selecting `AUXILIARY_BUS`, and then includes controller-specific Kconfig from `drivers/peci/controller/Kconfig`. Integration role: this is the entry point that gates the PECI core, auxiliary CPU driver, and controller drivers. Study note: the help text makes the intended deployment explicit: BMC-side Intel platform monitoring/control.
