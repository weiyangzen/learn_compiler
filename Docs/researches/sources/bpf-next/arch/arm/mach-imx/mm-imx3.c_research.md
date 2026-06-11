# Research: sources/bpf-next/arch/arm/mach-imx/mm-imx3.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/mm-imx3.c`
- Purpose: shared i.MX31/i.MX35 low-level mapping and idle behavior, including custom ioremap attributes and CCM-based WAIT mode entry.
- Important symbols: `mx3_ccm_base`, `imx3_idle()`, `imx3_ioremap_caller()`, `mx31_map_io()/imx31_init_early()`, `mx35_map_io()/imx35_init_early()`.
- Dependencies/integration/risk: changes device mappings from `MT_DEVICE` to `MT_DEVICE_NONSHARED` for most low peripherals, except L2CC; that memory-attribute policy is subtle and performance/correctness sensitive.
