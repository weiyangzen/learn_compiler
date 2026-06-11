# Research: sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-dai-adda.c

Source group: `group-004365-efda45fa31a3`
Grouped report: `Docs/researches/groups/group-004365-efda45fa31a3_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-dai-adda.c`
- Purpose: MT8183 ADDA DAI block, covering analog playback/capture routing, MTKAIF protocol setup, DMIC control, and UL/DL register programming.
- Important symbols/configuration: `mtk_dai_adda_driver[]` exposes `"ADDA"` playback/capture DAI; `mtk_adda_controls[]` adds the `MTKAIF_DMIC` user control; `mtk_dai_adda_hw_params()` programs `AFE_ADDA_DL_SRC2_*`, `AFE_ADDA_UL_SRC_CON0`, predistortion, IIR coefficients, and SDM gain; `set_mtkaif_rx()` selects MTKAIF protocol-specific pad/RX delay configuration.
- Dependencies: Uses `mtk-dai-adda-common.h` rate helpers, `mt8183-interconnection.h` input IDs, and MTKAIF calibration fields stored in `mt8183_afe_private`.
- Integration role: Supplies the analog codec-facing DAI and the DAPM supplies (`"ADDA Enable"`, `"ADDA Playback Enable"`, `"ADDA Capture Enable"`) that other blocks route through.
- Risks: `mtk_adda_ul_event()` contains several `regmap_update_bits()` calls with a zero mask, which are no-ops and look like programming bugs for DMIC setup. `set_mtkaif_rx()` trusts `mtkaif_phase_cycle[]` values from elsewhere without local validation.
- Study notes: Capture/post-power-down deliberately sleeps about one sample period at 8 kHz before AFE off, which is a small but explicit hardware timing requirement.
