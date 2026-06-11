# Research: sources/bpf-next/drivers/clk/ralink/clk-mt7621.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/ralink/clk-mt7621.c`
Purpose: MT7621 clock and reset controller driver spanning early OF clock registration, runtime platform registration, fixed clocks, gates, and reset-controller support.

- Important symbols: `mt7621_clks_base[]` defines dynamic `xtal`, `cpu`, `bus` clocks with custom `recalc_rate`; `mt7621_fixed_clks[]` and `mt7621_gates[]` provide derived and gated outputs; `mt7621_clk_early[]` bridges early boot registration into the platform driver; reset logic is in `mt7621_rst`.
- Dependencies: syscon/regmap for system and memory-controller registers, generic CCF APIs, OF clock provider APIs, reset-controller framework, DT bindings for clock/reset IDs.
- Integration role: early init (`CLK_OF_DECLARE_DRIVER`) registers base clocks from the syscon node so consumers can resolve them before platform probing; later `mt7621_clk_probe()` reuses those early clocks, adds fixed/gate clocks, and registers the reset controller/provider.
- Risks: many paths use `BUG_ON`/implicit assumptions about hardware encoding; `mt7621_gate.bit_idx` stores a bitmask despite the name suggesting an index; early registration stores global pointers in `mt7621_clk_early[]`, so lifecycle and single-instance assumptions are baked in.
- Study notes: notable split-phase design: early clock provider for boot-critical roots, then fuller platform driver for gates and resets.
