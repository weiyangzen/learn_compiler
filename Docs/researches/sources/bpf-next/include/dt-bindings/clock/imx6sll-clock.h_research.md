# Research: sources/bpf-next/include/dt-bindings/clock/imx6sll-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/imx6sll-clock.h`
i.MX6SLL follows the i.MX6 style with PLL/bypass entries, selectors, podfs, CCGR gate blocks, LDB display clocks, external audio clocks, GPIO clocks, and `IMX6SLL_CLK_END`. The file doubles as a map of CCGR groups, so integration study should separate top-tree clocks from CCGR-derived gates.
