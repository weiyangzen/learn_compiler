# Research: sources/bpf-next/arch/arm/mach-highbank/system.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-highbank/system.c`
- Purpose: restart implementation for Highbank.
- Important symbols: `highbank_restart()`, using `highbank_set_pwr_hard_reset()` or `highbank_set_pwr_soft_reset()`.
- Dependencies/integration/risk: simple infinite-idle loop after writing power request; assumes firmware/hardware consumes the request.
