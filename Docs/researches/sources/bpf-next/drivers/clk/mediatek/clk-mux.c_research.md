# Research: sources/bpf-next/drivers/clk/mediatek/clk-mux.c

Source group: `group-001112-00fdba09dfee`
Grouped report: `Docs/researches/groups/group-001112-00fdba09dfee_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mux.c`
- Purpose: MediaTek-specific mux/gate clock implementation on top of `regmap`, including fenced enable flows, hardware-voter support, and PLL-rate-change notifier support.
- Important symbols: `struct mtk_clk_mux`; ops tables `mtk_mux_clr_set_upd_ops`, `mtk_mux_gate_clr_set_upd_ops`, `mtk_mux_gate_fenc_clr_set_upd_ops`, `mtk_mux_gate_hwv_fenc_clr_set_upd_ops`; notifier path `devm_mtk_clk_mux_notifier_register()`.
- Dependencies: `regmap`, `device_node_to_regmap()`, `mtk_clk_get_hwv_regmap()`, Linux mux helpers like `clk_mux_determine_rate_flags()`, and MediaTek mux descriptors from `clk-mux.h`.
- Integration role: `mtk_clk_register_muxes()` converts `struct mtk_mux` tables into registered clocks and stores them in `clk_hw_onecell_data`; optional hardware-voter regmap is fetched from DT.
- Risks: `mtk_clk_register_mux()` allocates `clk_mux` before verifying required HWV regmap, then returns `dev_err_ptr_probe()` without freeing it; that is a visible leak path. Reparent bookkeeping is subtle: update bits are only asserted on value change, with deferred application when a disabled clock is later enabled.
- Study notes: fenced/HWV paths are the interesting hardware-specific behavior; compare enable/disable and `set_parent` paths to understand when status polling is against the main regmap vs hardware-voter regmap.
