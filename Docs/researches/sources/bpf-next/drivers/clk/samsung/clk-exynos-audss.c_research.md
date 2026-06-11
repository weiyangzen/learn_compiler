# Research: sources/bpf-next/drivers/clk/samsung/clk-exynos-audss.c

Source group: `group-001171-1d66f7c1f4eb`
Grouped report: `Docs/researches/groups/group-001171-1d66f7c1f4eb_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-exynos-audss.c`
- Purpose: platform driver for the Exynos Audio Subsystem clock controller, exposing mux/divider/gate clocks for audio bus, I2S, PCM, SRP, and optional ADMA/MST-related paths.
- Important symbols/configuration: fixed register map (`ASS_CLK_SRC`, `ASS_CLK_DIV`, `ASS_CLK_GATE`), static suspend-save list `reg_save`, and `struct exynos_audss_clk_drvdata` flags (`has_adma_clk`, `has_mst_clk`, `enable_epll`, `num_clks`) selected from DT compatibles.
- Probe flow: map registers, allocate onecell clock storage, optionally acquire and enable `pll_in` as `epll`, enable runtime PM, register muxes/dividers/gates with the CCF, then publish them with `of_clk_add_hw_provider()`. Parent names are overridden dynamically from optional DT clock inputs like `pll_ref`, `pll_in`, `cdclk`, `sclk_audio`, and `sclk_pcm_in`.
- PM/integration role: runtime suspend/resume simply save/restore the three AUDSS registers; system sleep hooks reuse runtime PM force suspend/resume. The driver uses raw CCF registration helpers instead of the Samsung table-driven CMU framework.
- Risks: `reg_base`, `clk_data`, and `epll` are file-global statics, so the implementation assumes a single instance and is not naturally multi-device safe. `has_mst_clk` is present in variant data but unused in visible code, which suggests either dead configuration or missing clock registration.
- More risks: teardown logic depends on clock IDs being laid out in specific contiguous ranges; changing the enum in the DT binding without updating teardown loops would mis-unregister clocks. Error handling is otherwise conventional.
- Study notes: this is an older-style hand-written driver compared with the declarative ARTPEC CMU files. It is useful for understanding the raw Linux clock registration primitives beneath Samsung’s helper macros.
