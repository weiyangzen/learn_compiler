# Research: sources/bpf-next/arch/arm/mach-omap2/opp2xxx.h

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/opp2xxx.h`
Purpose: macro-heavy definition layer for old-style OMAP2xxx PRCM/OPP tables. Important symbols are `struct prcm_config`, dozens of bitfield composition macros for 2420/2430 ratio sets and DPLL settings, speed constants (`S12M`, `S660M`, etc.), and exported table pointers like `omap2420_rate_table`, `omap2430_rate_table`, `rate_table`, `curr_prcm_set`. Dependencies are only preprocessor/standard types; integration role is encoding raw PRCM register values in data tables instead of deriving them at runtime. Risks: error-prone handwritten bit packing, duplicate/near-duplicate macro families, and a likely typo-like `MX_APLLS_CLIKIN_*` naming pattern worth treating carefully during refactors.
