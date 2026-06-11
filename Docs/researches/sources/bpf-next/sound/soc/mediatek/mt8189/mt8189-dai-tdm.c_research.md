# Research: sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-dai-tdm.c

Source group: `group-004370-da773bb22054`
Grouped report: `Docs/researches/groups/group-004370-da773bb22054_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-dai-tdm.c`
- Purpose: TDM/HDMI-DPTX playback DAI driver for `TDM` and `TDM_DPTX`, including channel mapping, MCLK/BCLK management, and HDMI output configuration.
- Important symbols: `struct mtk_afe_tdm_priv` stores BCK/MCLK rates and selected APLL; `mtk_dai_tdm_hw_params()` computes TDM width/channel layout, programs `AFE_TDM_CON1/2`, and, for DPTX, updates `AFE_DPTX_CON`; `mtk_dai_tdm_trigger()` toggles HDMI out, DPTX, and TDM enable bits.
- DAPM/configuration role: presents HDMI channel mux controls, a `TDM Playback Route` demux selecting `TDMOUT` vs `DPTXOUT`, and supplies for BCK/MCK/APLL/CG sequencing.
- Dependencies: relies on the core APLL/MCK helpers and on the memif named `HDMI` from `mt8189-afe-pcm.c`; the machine driver wires only `TDM_DPTX_BE` in the visible snippet.
- Integration role: turns the HDMI memif stream into serialized TDM or DP-TX output, with explicit channel-start programming for 2/4/6/8-channel layouts and HDMI channel-count propagation through `AFE_HDMI_OUT_CON0`.
- Risks: `get_dptx_ch()` maps only exact 2-channel to `DPTX_CHANNEL_2`; 4/6/8-channel streams all use the 8-channel mode plus an enable mask, which is probably deliberate but should be validated against HW docs. Clock validity is enforced strictly (`mclk_rate % bck_rate == 0`), so bad machine-driver sysclk choices fail stream setup.
- Study notes: start with `mtk_dai_tdm_hw_params()` and the DAPM route table; most behavior is there.
