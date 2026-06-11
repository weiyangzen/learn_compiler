# Research: sources/bpf-next/drivers/clk/bcm/clk-bcm2711-dvp.c

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-bcm2711-dvp.c`
Purpose: combined DVP reset controller and two gate clocks for BCM2711 HDMI 108MHz outputs. Important symbols: `clk_dvp`, `NR_CLOCKS`, `NR_RESETS`, `clk_dvp_parent`, and `clk_dvp_probe()`/`clk_dvp_remove()`. Dependencies: reset-simple core (`reset_simple_ops`), gate clock helpers using parent-by-index data, and one MMIO resource with separate clock/reset register windows. Integration/risk/study notes: clocks and resets share the same spinlock and base region; manual unregister in error/remove paths is required because clock registration here is not devm-managed, and the parent clock is abstracted only as DT parent index 0.
