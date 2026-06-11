# Research: sources/bpf-next/drivers/clk/clk-composite.c

Source group: `group-001095-5a76986eeaf4`
Grouped report: `Docs/researches/groups/group-001095-5a76986eeaf4_research.md`

## `sources/bpf-next/drivers/clk/clk-composite.c`
- Purpose: generic common-clock implementation for composite clocks that combine mux, rate-changing, and gate sub-blocks under one logical `clk_hw`.
- Important symbols/config: wrapper ops (`clk_composite_*`) delegate to component ops after rebinding child `hw->clk`; `__clk_hw_register_composite()` validates required callbacks, assembles a dynamic `struct clk_composite`, and exposes plain/devm registration and unregister helpers.
- Dependencies/integration/risk/study notes: this file is core infrastructure used by SoC drivers like `clk-bm1880.c` and `clk-fsl-sai.c`. Key risk points are subtle behavior in `clk_composite_determine_rate()` when both mux and rate ops exist, ordering heuristic in `set_rate_and_parent()` based on current recalculated rate, and ownership expectations: component `mux_hw/rate_hw/gate_hw` storage must outlive the composite.
