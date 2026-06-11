# Research: sources/bpf-next/drivers/clk/mvebu/armada-37xx-tbg.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/armada-37xx-tbg.c`
- Purpose: reads Time Base Generator configuration registers and exposes four fixed-factor clocks (`TBG-A/B` primary/secondary).
- Important symbols: `struct tbg_def`, `tbg_get_mult()`, `tbg_get_div()`, `NUM_TBG = 4`.
- Dependencies/integration: DT compatible `"marvell,armada-3700-tbg-clock"`; parent clock is obtained from the device’s default clock input.
- Risks/study notes: divider extraction clamps zero refdiv to `1`; registration errors are logged per-clock but provider registration still proceeds.
