# Research: sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-clk.c

Source group: `group-004366-e0cf0edb20ba`
Grouped report: `Docs/researches/groups/group-004366-e0cf0edb20ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-clk.c`
- Purpose: runtime clock orchestration for the MT8186 AFE: top-level enable/disable, APLL selection, master-clock setup, and clock handle discovery.
- Important symbols: `aud_clks[]` maps `CLK_*` enum values to clock names; `mt8186_afe_enable_clock()` powers core audio clocks; `mt8186_apll1_enable()/apll2_enable()` program tuner regs and high-definition engine bits; `mck_div[]` maps logical MCK outputs to mux/divider clocks.
- Dependencies: Linux CCF (`clk_prepare_enable`, `clk_set_parent`, `clk_set_rate`), regmap for `AFE_APLL*_TUNER_CFG` and `AFE_HD_ENGEN_ENABLE`, syscon phandles from DT, and `struct mt8186_afe_private`.
- Integration role: this file is the bridge between DAI/sample-rate demands and the SoC clock tree. PCM/DAI code calls into it indirectly via runtime PM and per-interface MCK setup.
- Risks: `mt8186_apll1_enable()` and `mt8186_apll2_enable()` ignore the return value of `apll*_mux_setting()`, so later steps can run on a failed mux transition; `mt8186_mck_enable()` does not unwind partially enabled clocks on parent/rate failure; `mt8186_init_clock()` tolerates missing `devm_clk_get()` results by storing `NULL`, which pushes errors to later runtime paths.
