# Research: sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-afe-clk.c

Source group: `group-004372-ad1a75189b04`
Grouped report: `Docs/researches/groups/group-004372-ad1a75189b04_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-afe-clk.c`
- Purpose: MT8195 audio clock-control implementation, including devm clock lookup, generic clk helpers, top clock-gate programming, AFE master enable, and APLL tuner setup/reference counting.
- Important symbols/config: `aud_clks[]` name table indexed by `MT8195_CLK_*`; `mt8195_afe_tuner_cfg` and `mt8195_afe_tuner_cfgs[]` describe per-APLL tuner registers/defaults; public helpers include `mt8195_afe_init_clock()`, `mt8195_afe_enable_main_clock()`, `mt8195_afe_enable_reg_rw_clk()`, and MCLK source selection helpers.
- Dependencies: Linux clk API, regmap, `mt8195_afe_private` from `mt8195-afe-common.h`, register constants from `mt8195-reg.h`, and `mt8195_audsys_clk_register()` for audsys-side registration.
- Integration role: shared infrastructure for PCM/DAI drivers to turn on register access, timing domains, AFE core clocks, and codec-facing MCLK/APLL sources; the exported `enable/disable_clk` wrappers are utility entry points for other MT8195 audio code.
- Risks: `aud_clks[]` must stay perfectly aligned with the enum in the header; most batch enable/disable paths ignore return values from helper calls; tuner refcount underflow is only clamped after decrement; only PLL1/PLL2 have explicit clock-gate handling even though configs exist for PLL3-PLL5; `enable_main_clock()` has no visible refcounting despite private fields existing for that elsewhere.
- Study notes: the file has three conceptual layers: clock discovery, thin clk wrappers, and SoC policy sequences. Rate policy is simple: multiples of 8 kHz use APLL1, others use APLL2.
