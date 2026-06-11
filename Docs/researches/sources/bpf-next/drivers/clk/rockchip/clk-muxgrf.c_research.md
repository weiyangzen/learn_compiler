# Research: sources/bpf-next/drivers/clk/rockchip/clk-muxgrf.c

Source group: `group-001165-265a2ced814e`
Grouped report: `Docs/researches/groups/group-001165-265a2ced814e_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-muxgrf.c`
- Purpose: regmap-backed mux clock for parent selection controlled through GRF rather than the main CRU.
- Important symbols: `struct rockchip_muxgrf_clock`; `rockchip_muxgrf_get_parent()`, `rockchip_muxgrf_set_parent()`, `rockchip_muxgrf_clk_ops`; registration helper `rockchip_clk_register_muxgrf()`.
- Dependencies/config: regmap, generic mux semantics, optional `CLK_MUX_HIWORD_MASK`.
- Integration role: reusable helper for GRF-controlled parent selectors, parallel to `clk-gate-grf.c`.
- Risks: `get_parent()` ignores `regmap_read()` errors. This helper uses raw index values and does not support mux tables.
- Study notes: rate selection delegates to standard `__clk_mux_determine_rate`, so only storage/backend access is custom.
