# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7366.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7366.c`
- Near-twin of SH7343 with a slightly different PLL rule (`div = 2` when PLL disabled), a narrower DIV4 mask for `DIV4_I`, and a different MSTP inventory. It still registers main clocks, dividers, and MSTP gates in `arch_clk_init()`.
- Integration is entirely through `clk_register`, `sh_clk_div4_register`, `sh_clk_div6_register`, and `sh_clk_mstp_register`. Study note: compare against SH7343 to see how Renesas reused the same framework with small SoC-specific register semantics.
