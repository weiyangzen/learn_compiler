# Research: sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-afe-clk.h

Source group: `group-004372-ad1a75189b04`
Grouped report: `Docs/researches/groups/group-004372-ad1a75189b04_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-afe-clk.h`
- Purpose: public clock-control interface and enum definitions for MT8195 audio code.
- Important symbols/config: clock IDs (`MT8195_CLK_*`), MCLK source selectors (`MT8195_MCK_SEL_*`), audio PLL IDs (`MT8195_AUD_PLL*`), and prototypes for initialization, clk manipulation, parent/rate selection, and main/reg-rw clock sequences.
- Dependencies: forward declarations of `struct mtk_base_afe` and `struct clk`; implemented by `mt8195-afe-clk.c`.
- Integration role: indexing contract for `afe_priv->clk[]` and the shared header other MT8195 DAI/PCM code uses to request clocks or compute MCLK source/rate decisions.
- Risks: enum order is ABI-like inside the driver because it indexes `aud_clks[]`; `MT8195_MCK_SEL_*` exposes more selectors than `mt8195_afe_get_mclk_source_clk_id()` currently handles, so callers must not assume all selectors resolve to a source clock.
- Study notes: when tracing any MT8195 clock use, start from the enum ID here, then find its string in `aud_clks[]`, then look for the caller’s enable/set-parent sequence in the `.c` file.
