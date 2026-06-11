# Research: sources/bpf-next/drivers/clk/sunxi/clk-factors.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi/clk-factors.c`
Purpose: generic legacy “factors” clock implementation covering adjustable N/K/M/P style clocks with optional mux and gate. Important symbols/config: `clk_factors_recalc_rate()`, `clk_factors_determine_rate()`, `clk_factors_set_rate()`, and registration helpers `sunxi_factors_register*()` that build composite clocks from per-clock factor callbacks. Dependencies/integration: this is the core infrastructure used by legacy `clk-mod0.c` and other old sunxi drivers, not by `sunxi-ng`. Risks/study notes: rate calculation is callback-driven, cleanup comments admit composite-clock leakage on some error paths, and register write stabilization uses a crude delay proportional to target rate.
