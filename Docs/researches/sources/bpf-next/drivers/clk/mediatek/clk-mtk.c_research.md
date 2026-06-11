# Research: sources/bpf-next/drivers/clk/mediatek/clk-mtk.c

Source group: `group-001112-00fdba09dfee`
Grouped report: `Docs/researches/groups/group-001112-00fdba09dfee_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mtk.c`
- Purpose: shared MediaTek clock-provider glue for allocating `clk_hw_onecell_data`, registering fixed/factor/composite/divider/gate/mux clocks, wiring OF providers, runtime PM, and optional reset-controller setup.
- Important symbols: `cg_regs_dummy` and `mtk_clk_dummy_ops` support placeholder clocks; `mtk_alloc_clk_data()`/`mtk_devm_alloc_clk_data()` initialize every slot to `ERR_PTR(-ENOENT)`; `__mtk_clk_simple_probe()` is the main orchestration path driven by `struct mtk_clk_desc`.
- Dependencies: Linux CCF APIs (`clk_hw_register_*`, `of_clk_add_hw_provider`), MediaTek mux/gate helpers from `clk-mux.h`/`clk-gate.h`, OF I/O mapping, runtime PM, and reset registration via `mtk_register_reset_controller_with_dev()`.
- Integration role: platform-specific MediaTek drivers populate `mtk_clk_desc`; this file turns those tables into a full provider, including shared-I/O handling and optional notifier/reset hooks.
- Risks: composite registration unwind has a likely bug, checking `clk_data->hws[mcs->id]` instead of `mc->id` inside the error loop; `num_clks` assumes IDs fit the summed count, so sparse/non-dense IDs would break indexing.
- Study notes: read this first to understand MediaTek probe/remove lifetime and the expected descriptor contract before diving into per-SoC tables.
