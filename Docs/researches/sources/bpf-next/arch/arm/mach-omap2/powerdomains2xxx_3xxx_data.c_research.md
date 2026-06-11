# Research: sources/bpf-next/arch/arm/mach-omap2/powerdomains2xxx_3xxx_data.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/powerdomains2xxx_3xxx_data.c`
Purpose: shared OMAP2/3 powerdomain data reused by more specific family tables. Important symbols are `gfx_omap2_pwrdm` and `wkup_omap2_pwrdm`, with their allowed states, memory-bank characteristics, and voltage-domain names. Dependencies are `powerdomain.h`, `prcm-common.h`, and PRM register-module identifiers. Risk/study note: comments note that `gfx_omap2_pwrdm` is not present on some 3430 revisions, so higher-level init code must filter appropriately.
