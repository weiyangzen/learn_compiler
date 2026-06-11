# Research: sources/bpf-next/arch/arm/mach-highbank/core.h

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-highbank/core.h`
- Purpose: shared Highbank declarations.
- Important symbols: `highbank_restart()`, `scu_base_addr`, conditional `highbank_pm_init()`, `highbank_smc1()`.
- Dependencies/integration/risk: thin glue header; `highbank_pm_init()` becomes no-op without suspend support.
