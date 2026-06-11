# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-h3.h

Source group: `group-001188-517dbc1b34b4`
Grouped report: `Docs/researches/groups/group-001188-517dbc1b34b4_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-h3.h`
- Purpose: local clock ID definitions for H3/H5 shared CCU code.
- Important symbols/configuration: numbering for PLLs, bus clocks, and module clocks; separate total counts `CLK_NUMBER_H3` and `CLK_NUMBER_H5`.
- Dependencies: H3 DT clock/reset binding headers.
- Integration role: both exported hardware tables in `ccu-sun8i-h3.c` rely on these indices.
- Risks: same driver supports two ABI shapes; choosing the wrong count or mapping would expose missing clocks or truncate valid ones.
- Study notes: comments document which PLL outputs are exported directly and where numbering intentionally skips internal/generated clocks.
