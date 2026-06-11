# Research: sources/bpf-next/arch/arm/mach-zynq/pm.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-zynq/pm.c`
- Purpose: late DDR controller PM tuning for Zynq.
- Important symbols: `ddrc_base`; `zynq_pm_ioremap()`; `zynq_pm_late_init()` sets `DDRC_CLOCKSTOP_MASK` in `DDRC_DRAM_PARAM_REG3_OFFS`.
- Dependencies/integration: called from `zynq_init_late()` after core PM init.
- Risks/study notes: if DDRC mapping fails, code only warns and leaves clock-stop support disabled.
