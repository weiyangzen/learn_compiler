# Research: sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-afe-clk.c

Source group: `group-004374-c83337696490`
Grouped report: `Docs/researches/groups/group-004374-c83337696490_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-afe-clk.c`
- Purpose: implements MT8365 AFE clock acquisition, gate control, AFE main-enable sequencing, and APLL-related helper paths.
- Important symbols/configuration: `aud_clks[]` maps `MT8365_CLK_*` enum indices to DT clock names consumed via `devm_clk_get()`. `get_top_cg_reg()` and `get_top_cg_mask()` translate logical `MT8365_TOP_CG_*` gate IDs into `AUDIO_TOP_CON0/1` register bits. `mt8365_afe_enable_main_clk()` enables `top_audio_sel`, ungates top AFE, and sets `AFE_DAC_CON0` bit 0 via `mt8365_afe_enable_afe_on()`.
- Reference counting is central: `top_cg_ref_cnt[]`, `afe_on_ref_cnt`, and `apll_tuner_ref_cnt[]` prevent premature disable. Spinlocks protect fast gate/refcount paths; `afe_clk_mutex` serializes APLL tuner register programming.
- APLL handling: `mt8365_afe_enable_apll_associated_cfg()` enables either `ENGEN1` or `ENGEN2`, ungates 22M/24M and tuner clocks, toggles `AFE_HD_ENGEN_ENABLE`, then programs `AFE_APLL_TUNER_CFG` or `CFG1`. Disable does the reverse.
- Dependencies: uses `mt8365-afe-common.h` enums and private state, `mt8365-reg.h` register/mask definitions, `mtk-base-afe.h`, common Linux clock and regmap APIs.
- Integration role: shared utility layer called by the platform driver and DAI implementations before touching most audio registers. It centralizes hardware power sequencing assumptions.
- Risks: `mt8365_afe_enable_main_clk()` ignores `clk_prepare_enable()` return value for `top_audio_sel`; failures could be hidden. `mt8365_afe_hd_engen_disable()` writes `~AFE_22M_PLL_EN`/`~AFE_24M_PLL_EN` as the value in `regmap_update_bits()`, which works only because masked bits collapse to zero but is harder to read and easy to misuse elsewhere. EMI clock hooks are stubs, so SRAM overflow fallback to DRAM currently has no real bus-clock management here.
- Study notes: understand this file together with the `MT8365_TOP_CG_*` enum and `AUDIO_TOP_CON*` bit defines. The driver models “clock enable” as both Linux clock tree operations and Mediatek-local top clock gating bits.
