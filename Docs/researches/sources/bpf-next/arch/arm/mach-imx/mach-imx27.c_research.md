# Research: sources/bpf-next/arch/arm/mach-imx/mach-imx27.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/mach-imx27.c`
- Purpose: DT machine descriptor and static IO mapping for i.MX27.
- Important symbols: `imx27_io_desc`, `mx27_map_io()`, `imx27_init_early()`, `imx27_pm_init`.
- Dependencies/integration/risk: uses static mapping rather than late `ioremap`; map coverage comments are useful study notes for legacy peripheral layout.
