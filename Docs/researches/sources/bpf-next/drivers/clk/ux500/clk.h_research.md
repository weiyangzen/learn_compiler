# Research: sources/bpf-next/drivers/clk/ux500/clk.h

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/ux500/clk.h`
Shared local header for Ux500 clock helpers. It exposes constructor-style registration functions for PRCC, PRCMU, PRCMU clkout, and sysctrl-backed clocks; it is the glue between helper implementations and platform assembly files such as `u8500_of_clk.c` and `abx500-clk.c`. Study note: function signatures show the design split clearly: PRCC uses physical MMIO bases, PRCMU uses logical clock IDs, and sysctrl uses per-register bitfield descriptions.
