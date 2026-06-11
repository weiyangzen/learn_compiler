# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun9i-a80.h

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun9i-a80.h`
Purpose: local clock index map for the A80 main CCU. Important symbols/config: IDs expose major PLLs, CPU/interconnect clocks, then rely on binding-provided continuation for module and bus gates; `CLK_NUMBER` ends at `CLK_BUS_UART5 + 1`. Dependencies/integration: used directly by `sun9i_a80_hw_clks` indexing in the `.c` file. Risks/study notes: comments indicate some clocks are exported to PRCM instead of only local consumers, so numbering reflects hardware partitioning rather than just file order.
