# Research: sources/bpf-next/drivers/clk/x86/clk-pmc-atom.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/x86/clk-pmc-atom.c`
BayTrail/CherryTrail PMC platform-clock driver. It registers fixed parent clocks from platform data, then per-`PMC_CLK_NUM` mux/gate clocks backed by PMC registers, plus two clkdev aliases (`mclk`, `ether_clk`). `struct clk_plt` handles register updates under a per-clock spinlock; helpers translate hardware encoding to parent index/enabled state. Risks/study notes: parent names are heap-managed carefully, critical clocks can be auto-marked based on firmware-enabled state, and the design assumes platform data fully describes parent clocks and PMC base/register layout.
