# Research: sources/bpf-next/arch/arm/mach-lpc32xx/pm.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-lpc32xx/pm.c`
- High-level suspend implementation. It copies `lpc32xx_sys_suspend` into IRAM, calls it there after cache flush, then restores original IRAM contents; `lpc32xx_pm_init()` also enables automatic SDRAM clock disable on self-refresh and registers suspend ops.
- Dependencies: IRAM base macros, `lpc32xx_sys_suspend_sz`, and the assembly routine in `suspend.S`. Risks/study notes: suspend is IRAM-copy based because DRAM may disappear; temporary IRAM backup uses `kmemdup()` of live executable memory.
