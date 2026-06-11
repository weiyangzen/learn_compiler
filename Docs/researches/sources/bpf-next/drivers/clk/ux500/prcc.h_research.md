# Research: sources/bpf-next/drivers/clk/ux500/prcc.h

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/ux500/prcc.h`
Tiny shared constants header for PRCC indexing. It defines six logical peripheral clusters, 32 peripherals per cluster, and `enum clkrst_index` that compensates for missing `CLKRST4`. Integration role: both the clock and reset sides use this numbering scheme to map DT arguments/IDs onto sparse hardware blocks.
