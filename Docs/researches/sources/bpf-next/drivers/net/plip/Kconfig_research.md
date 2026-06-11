# Research: sources/bpf-next/drivers/net/plip/Kconfig

Source group: `group-002702-ad9400fa6121`
Grouped report: `Docs/researches/groups/group-002702-ad9400fa6121_research.md`

## `sources/bpf-next/drivers/net/plip/Kconfig`
Purpose: Kconfig entry for enabling the PLIP parallel-port networking driver.
Important symbols/config: `config PLIP` is tristate and depends on `PARPORT`; help text explains mode 0 vs mode 1 cables, legacy interoperability, documentation locations, and module name `plip`.
Dependencies/integration: build-time only, wiring PLIP into the kernel configuration menu.
Risks/study notes: purely descriptive, but useful for understanding supported hardware assumptions and historical constraints of the PLIP stack.
