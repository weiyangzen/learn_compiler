# Research: sources/bpf-next/arch/arm/mach-imx/mach-imx1.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/mach-imx1.c`
- Purpose: DT machine descriptor for i.MX1.
- Important symbols: `imx1_init_early()` sets `MXC_CPU_MX1`, `imx1_dt_board_compat`, machine restart via `mxc_restart`.
- Dependencies/integration/risk: minimal platform file; most behavior is delegated elsewhere.
