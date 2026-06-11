# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-a83t.h

Source group: `group-001188-517dbc1b34b4`
Grouped report: `Docs/researches/groups/group-001188-517dbc1b34b4_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-a83t.h`
- Purpose: local clock ID definitions for A83T CCU export ordering.
- Important symbols/configuration: IDs for dual CPU PLLs/clocks, `CLK_CCI400`, `CLK_DRAM`, `CLK_MBUS`, and `CLK_NUMBER` as `CLK_GPU_HYD + 1`.
- Dependencies: A83T DT clock/reset binding headers.
- Integration role: matches the `sun8i_a83t_hw_clks` array and external consumers.
- Risks: comments indicate some clocks are exported through other blocks, so index gaps are intentional and must remain stable.
- Study notes: unlike earlier headers, this one reflects a bigger multimedia/dual-cluster topology.
