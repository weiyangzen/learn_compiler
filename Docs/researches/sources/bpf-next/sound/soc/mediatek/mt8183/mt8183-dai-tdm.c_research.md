# Research: sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-dai-tdm.c

Source group: `group-004365-efda45fa31a3`
Grouped report: `Docs/researches/groups/group-004365-efda45fa31a3_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-dai-tdm.c`
- Purpose: MT8183 TDM/HDMI playback DAI block, including HDMI channel muxing, TDM framing, and MCLK/BCLK control.
- Important symbols/configuration: `struct mtk_afe_tdm_priv` caches TDM mode, inversion flags, MCLK/BCLK IDs and rates; `mtk_dai_tdm_hw_params()` computes MCLK/BCLK, programs `AFE_TDM_CON1/2` and `AFE_HDMI_OUT_CON0`; `hdmi_ch*_mux_control` exposes per-output channel remapping on `AFE_HDMI_CONN0`.
- Dependencies: Uses APLL/MCK services from `mt8183-afe-clk.h`, format helpers from ALSA PCM params, and register definitions in `mt8183-reg.h`.
- Integration role: This is the SoC-side BE for HDMI or external TDM sinks. Machine drivers bind their `"TDM"` BE links here and may additionally supply an HDMI codec.
- Risks: `mtk_dai_tdm_hw_params()` only sets the BCK inversion bit when inversion is requested; it does not explicitly clear it for non-inverted streams, so stale state may persist across sessions. `get_tdm_ch_per_sdata()` silently forces 2-channel-per-sdata in I2S mode and channel-group rounding in TDM mode.
- Study notes: The DAPM route model is rich: TDM output depends on HDMI channel mux widgets, `aud_tdm_clk`, `TDM_BCK`, `TDM_MCK`, and then the chosen APLL, making clock dependencies visible in power graphs.
