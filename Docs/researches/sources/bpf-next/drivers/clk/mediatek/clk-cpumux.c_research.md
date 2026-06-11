# Research: sources/bpf-next/drivers/clk/mediatek/clk-cpumux.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-cpumux.c`
Defines CPU parent-selection clocks backed by regmap, via `struct mtk_clk_cpumux` and exported batch helpers `mtk_clk_register_cpumuxes()` / `mtk_clk_unregister_cpumuxes()`. It consumes `struct mtk_composite` metadata from SoC files, integrates early CPU clock routing into `clk_hw_onecell_data`, and the main risks are parent index/register-width mismatches and the duplicate-ID/partial-registration error path that relies on callers pre-sizing `clk_data` correctly.
