# Research: sources/bpf-next/drivers/clk/starfive/Makefile

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/starfive/Makefile`
- Purpose: object list for StarFive clock drivers.
- Important symbols/configuration: common core `clk-starfive-jh71x0.o` is built when `CONFIG_CLK_STARFIVE_JH71X0`; SoC/domain objects map directly to Kconfig symbols.
- Dependencies/integration: reflects shared-core plus per-controller driver structure.
- Risks/study notes: none beyond standard config/object mapping.
