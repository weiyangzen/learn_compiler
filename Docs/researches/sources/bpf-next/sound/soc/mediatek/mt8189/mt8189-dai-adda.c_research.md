# Research: sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-dai-adda.c

Source group: `group-004370-da773bb22054`
Grouped report: `Docs/researches/groups/group-004370-da773bb22054_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-dai-adda.c`
- Purpose: analog/digital codec-path DAI driver for on-SoC ADDA, AP DMIC, and MTKAIF-related capture/playback controls.
- Important symbols: `adda_dl_rate_transform()` and `adda_ul_rate_transform()` map ALSA rates to ADDA register encodings; `mtk_adda_ul_src_enable_dmic()` programs DMIC-specific source/gain settings; `set_playback_hw_params()` and `set_capture_hw_params()` write the key ADDA SRC/IIR/SDM registers; `mt6363_vs1_vote()` coordinates an external PMIC VS1 vote.
- DAPM/configuration role: exposes `ADDA`, `ADDA_CH34`, `AP_DMIC`, and `AP_DMIC_CH34` DAIs; builds playback mixers (`ADDA_DL_CH*`), UL muxes (`ADDA_UL_Mux`, `ADDA_CH34_UL_Mux`), and ordered supplies for clocks, MTKAIF config, DMIC enable, FIFOs, and PMIC voting.
- Dependencies: uses SoC clock helpers (`mt8189-afe-clk.h`), AFE register definitions, and interconnect indices. It stores per-DAI private state in `afe_priv->dai_priv[]`, sharing ADDA private state with the AP DMIC DAIs.
- Integration role: this is the source/sink named by many routes in `mt8189-afe-pcm.c` (`ADDA Capture`, `ADDA_UL_Mux`, `AP DMIC Capture`, etc.) and by the machine driver BE links.
- Risks: several mixer entries look typo-prone, e.g. `"DL6_CH2"` in `mtk_adda_dl_ch4_mix[]` uses `I_DL6_CH1`, and `"DL8_CH2"` uses `I_DL8_CH1`; those mismatches are visible in the snippet. The UL mux enum includes `"AP_DMIC_MULTI_CH"` but the visible routes do not wire that choice. PMIC vote behavior depends on `afe_priv->pmic_regmap`, which must be populated elsewhere.
- Study notes: the fast path is `mtk_dai_adda_hw_params()` plus the DAPM event handlers `mtk_adda_ul_event()`, `mtk_adda_mtkaif_cfg_event()`, and the VS1 voter callbacks.
