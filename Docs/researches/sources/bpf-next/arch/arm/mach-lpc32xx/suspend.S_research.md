# Research: sources/bpf-next/arch/arm/mach-lpc32xx/suspend.S

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-lpc32xx/suspend.S`
- Low-level IRAM suspend code. It puts SDRAM into self-refresh, switches from run to direct-run, disables the HCLK PLL, enters halt mode, restores the PLL and DRAM clocks after wake, and exits self-refresh before returning.
- Dependencies are the MMIO constants in `lpc32xx.h` and the copy/size linkage expected by `pm.c`. Study note: the routine stores caller registers in a scratch area within the copied IRAM image itself.
