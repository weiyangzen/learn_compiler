# Research: sources/bpf-next/drivers/pmdomain/starfive/Kconfig

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/starfive/Kconfig`
Purpose: build-time option for StarFive JH71XX PMU power-domain support. Important symbols/configuration: `CONFIG_JH71XX_PMU` depends on `PM`, `ARCH_STARFIVE || COMPILE_TEST`, defaults on `ARCH_STARFIVE`, and selects `PM_GENERIC_DOMAINS`. Dependencies/integration: enables `jh71xx-pmu.o`. Risks/study notes: configuration is straightforward.
