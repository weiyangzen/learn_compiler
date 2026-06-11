# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2a/clock-sh7264.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/clock-sh7264.c`
More modern clock tree for SH7264, defining fixed root clocks (`r_clk`, `extal_clk`), a PLL clock, DIV4-derived CPU/peripheral clocks, and MSTP-gated module clocks with clkdev lookups. `arch_clk_init()` registers all of them, deriving `pll1_div` from mode pins; this is a full platform clock topology rather than simple per-class recalc ops.
