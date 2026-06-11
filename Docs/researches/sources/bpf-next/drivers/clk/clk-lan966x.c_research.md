# Research: sources/bpf-next/drivers/clk/clk-lan966x.c

Source group: `group-001096-2daea2f50a20`
Grouped report: `Docs/researches/groups/group-001096-2daea2f50a20_research.md`

## `sources/bpf-next/drivers/clk/clk-lan966x.c`
- Purpose: Microchip LAN966x/LAN969x clock driver for configurable generic clocks plus a small bank of simple gated clocks.
- Key symbols: `lan966x_gck_ops` supports enable, mux, divider, and recalc; `lan966x_match_data` selects names/counts per SoC; `lan966x_gate_clk_register()` layers generic `clk-gate` helpers on a second MMIO region.
- Integration: platform driver with OF match data, `clk_hw_onecell_data`, and optional second resource for gate-only clocks.
- Risks/study notes: `base` and `init` are file-global mutable state, so the implementation assumes a single active controller instance; `determine_rate()` uses `<= DIV_MAX` while the register stores `div - 1`, so the divisor edge looks easy to get wrong.
