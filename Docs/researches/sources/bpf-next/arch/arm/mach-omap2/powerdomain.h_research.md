# Research: sources/bpf-next/arch/arm/mach-omap2/powerdomain.h

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/powerdomain.h`
Purpose: public data model and API for OMAP powerdomains. Important symbols are power-state constants (`PWRDM_POWER_*`, `PWRSTS_*`), feature flags (`PWRDM_HAS_HDWR_SAR`, `PWRDM_HAS_MPU_QUIRK`, `PWRDM_HAS_LOWPOWERSTATECHANGE`), `struct powerdomain`, `struct pwrdm_ops`, and the full exported API surface. Dependencies are basic Linux types/list/spinlock only; integration role is defining the ABI between SoC data tables, the common framework, and arch-specific register backends. Risk/study note: many fields are SoC-generation-specific, so studying a given data file requires knowing which subset of struct fields its backend actually honors.
