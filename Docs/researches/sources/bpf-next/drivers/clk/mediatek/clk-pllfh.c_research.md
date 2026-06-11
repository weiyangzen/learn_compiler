# Research: sources/bpf-next/drivers/clk/mediatek/clk-pllfh.c

Source group: `group-001112-00fdba09dfee`
Grouped report: `Docs/researches/groups/group-001112-00fdba09dfee_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-pllfh.c`
- Purpose: extends MediaTek PLL support with FHCTL/frequency-hopping-backed rate changes when DT enables it.
- Important symbols: `to_mtk_fh()`, `mtk_fhctl_set_rate()`, `fhctl_parse_dt()`, `pllfh_init()`, `mtk_clk_register_pllfhs()`, `mtk_clk_unregister_pllfhs()`.
- Dependencies: base PLL logic from `clk-pll.*`, FHCTL helpers from `clk-fhctl.h`, DT parsing of compatible node plus `clocks` and `mediatek,hopping-ssc-percent` properties.
- Integration role: at registration time each PLL either uses plain `mtk_clk_register_pll()` or FHCTL-backed `mtk_clk_register_pllfh()` based on `mtk_pllfh_data.state.fh_enable`.
- Risks: DT parsing updates `pllfh_data.state.base` with a shared `of_iomap()` result and unmapping is deferred to unregister; incorrect FH-compatible node or clock IDs silently fall back to non-FH PLLs. The file assumes `fhctl_get_ops()` and offset tables are valid for the selected `fh_ver`.
- Study notes: this is mostly a wrapper layer; the interesting logic is the decision to swap only the `set_rate` implementation while reusing ordinary PLL prepare/recalc/determine callbacks.
