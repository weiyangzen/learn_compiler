# Research: sources/bpf-next/drivers/clk/mvebu/kirkwood.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/mvebu/kirkwood.c`
- Purpose: early clock init for Marvell Kirkwood-family SoCs; derives core clocks from sample-at-reset (SAR) bits, registers gate clocks, and exposes one muxed `"powersave"` clock from the gating block.
- Important symbols: SAR decode macros (`SAR_KIRKWOOD_CPU_FREQ`, `SAR_KIRKWOOD_L2_RATIO`), SoC-specific freq tables, `kirkwood_get_*`/`mv88f6180_get_*` helpers, `coreclk_soc_desc` instances, `kirkwood_gating_desc`, `kirkwood_mux_desc`, and `CLK_OF_DECLARE(...)` entries.
- Dependencies: Linux CCF APIs, OF helpers, MMIO via `readl()`, and mvebu-specific helpers from `"common.h"` (`mvebu_coreclk_setup`, `mvebu_clk_gating_setup`, `ctrl_gating_lock`).
- Integration role: bridges DT compatibles (`marvell,kirkwood-core-clock`, `marvell,mv88f6180-core-clock`, `marvell,mv98dx1135-core-clock`) to runtime clock topology; also locates sibling `"marvell,kirkwood-gating-clock"` node and attaches gates/muxes there.
- Risks: unsupported SAR values map to `0` frequencies or `{0,1}` ratios with no explicit failure path; `kirkwood_clk_muxing_setup()` leaks/keeps mapped base intentionally after provider registration and only partially unwinds on errors; mux lookup keys on `mux->shift`, so DT clock spec must match register bit positions exactly.
- Study notes: three SoC variants differ only in TCLK/CPU/ratio decode policy; `mv88f6180` fixes CPU:L2 at 1:2, while `mv98dx1135` hardcodes TCLK to 166.666667 MHz.
