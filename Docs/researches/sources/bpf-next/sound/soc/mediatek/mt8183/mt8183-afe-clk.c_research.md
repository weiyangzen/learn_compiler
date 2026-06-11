# Research: sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-afe-clk.c

Source group: `group-004365-efda45fa31a3`
Grouped report: `Docs/researches/groups/group-004365-efda45fa31a3_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-afe-clk.c`
- Purpose: Clock-control implementation for MT8183 AFE, including top-level audio clocks, APLL management, and per-port MCLK/BCLK dividers.
- Important symbols/configuration: `aud_clks[]` maps local enum IDs to clock names from DT/CCF; `mt8183_afe_enable_clock()` enables infra/audio muxes and I2S BCLK switch clocks; `mt8183_apll1_enable()/apll2_enable()` program tuner registers and `AFE_HD_ENGEN_ENABLE`; `mck_div[]` maps logical MCK IDs to mux/divider clocks.
- Dependencies: Uses `struct mt8183_afe_private` from `mt8183-afe-common.h`, register definitions from `mt8183-reg.h`, and shared `mtk_base_afe`.
- Integration role: Called by runtime PM and by I2S/TDM DAPM events. It is the sole layer translating audio-rate needs into CCF parent selection and divider programming.
- Risks: `mt8183_apll1_enable()` and `mt8183_apll2_enable()` ignore the return value of `apll1_mux_setting()/apll2_mux_setting()`, so mux-setup failures do not stop later tuner programming. `mt8183_get_apll_by_name()` treats any non-`"APLL1"` string as APLL2, which hides bad inputs.
- Study notes: Rate family selection is simple: multiples of 8 kHz use APLL2 (196.608 MHz), others use APLL1 (180.6336 MHz). `MT8183_I2S5_MCK` is explicitly unsupported in `mt8183_mck_enable()/disable()`.
