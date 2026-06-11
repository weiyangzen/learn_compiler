# Research: sources/bpf-next/drivers/reset/starfive/Kconfig

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/starfive/Kconfig`
- Purpose: Kconfig for StarFive reset drivers.
- Key symbols/config: hidden base symbol `RESET_STARFIVE_JH71X0`; JH7100 is built-in style and depends on `ARCH_STARFIVE || COMPILE_TEST`; JH7110 depends on `CLK_STARFIVE_JH7110_SYS` and selects `AUXILIARY_BUS`.
- Dependencies/integration: JH7110 reset support is architected as an auxiliary child of the clock driver, unlike JH7100.
- Risks/study notes: `bool` rather than `tristate`, so these drivers are not modular.
