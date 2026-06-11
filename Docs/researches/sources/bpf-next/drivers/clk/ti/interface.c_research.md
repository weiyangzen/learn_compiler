# Research: sources/bpf-next/drivers/clk/ti/interface.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/ti/interface.c`
Purpose: registration of OMAP interface clocks, which are gate-like clocks with interface-specific wait behavior. It wraps `omap2_dflt_clk_enable/disable/is_enabled` with `ti_interface_clk_ops`, and setup functions pick appropriate `clk_hw_omap_ops` variants (`clkhwops_iclk_wait`, `clkhwops_iclk`, or SoC-specific wait hooks). Integration role: this is the dedicated path for `ti,omap3-interface-clock`-style DT nodes, separate from generic gates because interface clocks often have nonstandard IDLEST semantics. Dependencies are TI register decoding and the ops exported from `clkt_iclk.c`/`clkt_dflt.c`. Risks/study notes: setup requires exactly one parent and one register description; wrong compatible means the wrong wait/idle strategy, which can manifest as hangs or false readiness.
