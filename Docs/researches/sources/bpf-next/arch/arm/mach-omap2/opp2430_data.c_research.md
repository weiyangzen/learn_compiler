# Research: sources/bpf-next/arch/arm/mach-omap2/opp2430_data.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/opp2430_data.c`
Purpose: same legacy PRCM-set table model as 2420, but for OMAP2430 with its different clock-domain topology. Key symbol is `omap2430_rate_table[]`, again sorted fast-to-slow with bypass entries and a zero sentinel, using `R1`/`R2` ratio macros and associated DPLL settings from `opp2xxx.h`. Dependencies and integration role match `opp2420_data.c`: it is consumed by OMAP2xxx clock code rather than generic OPP infrastructure. Risk/study note: this is another deprecated static table with missing voltage data and missing 19.2MHz coverage.
