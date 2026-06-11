# Research: sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-dai-adda.c

Source group: `group-004371-27ea7cf99c5b`
Grouped report: `Docs/researches/groups/group-004371-27ea7cf99c5b_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-dai-adda.c`
- Implements analog/digital ADDA endpoints: playback, capture, AP DMIC capture, CH34 variants, sidetone filter control, MTKAIF protocol/delay programming, and related DAPM routes.
- Important symbols: `mtk_dai_adda_hw_params()` programs DL/UL sample-rate-dependent registers; `mtk_adda_ul_event()`/`mtk_adda_ch34_ul_event()` switch GPIOs and DMIC mode; `mtk_adda_mtkaif_cfg_event()` applies protocol-2 clock/phase delay settings; `mtk_stf_event()` loads sidetone FIR coefficients based on current UL rate.
- Dependencies: clock helpers, GPIO request API, interconnection IDs, `mtk-dai-adda-common.h` rate helpers, and regmap-heavy register programming.
- Integration role: provides the codec-adjacent DAI block inside the AFE, bridging MEMIF routes to MTKAIF, AP DMIC, DAC/ADC engines, and sidetone.
- Risks: one visible routing inconsistency is in `mtk_adda_dl_ch4_mix[]`, where `"DL6_CH2"` uses source ID `I_DL6_CH1`; several event paths change persistent calibration/config bits based on string-matched widget names; sidetone coefficient loading has a bounded retry loop but only warns on failure.
- Study note: the driver supports both standard ADDA and an “ADDA6/CH34” path, and some capture behavior depends on runtime flags stored in `mt8192_afe_private` rather than static DT-only configuration.
