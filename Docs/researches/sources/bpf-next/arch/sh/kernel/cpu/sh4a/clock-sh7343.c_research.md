# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7343.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7343.c`
- SH7343 clock tree description: root clocks (`r_clk`, `extal_clk`, optional `dll_clk`, `pll_clk`), DIV4/DIV6 derived clocks, many MSTP gates, and `clk_lookup` entries binding clocks to device IDs. `arch_clk_init()` selects PLL parent based on `PLLCR`.
- Dependencies are the SH legacy clock framework and device-name-based `clkdev` lookup. Risk is that enable-on-init flags encode boot assumptions; wrong defaults can leave essential blocks gated.
