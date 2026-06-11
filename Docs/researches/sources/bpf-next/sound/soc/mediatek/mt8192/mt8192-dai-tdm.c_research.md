# Research: sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-dai-tdm.c

Source group: `group-004371-27ea7cf99c5b`
Grouped report: `Docs/researches/groups/group-004371-27ea7cf99c5b_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-dai-tdm.c`
- Implements the TDM/HDMI-style playback path: HDMI channel muxing, TDM formatting, BCK/MCK control, DAPM wiring, and sysclk/fmt negotiation.
- Important symbols: `struct mtk_afe_tdm_priv` caches output mode, clock inversion, BCK/MCK IDs/rates, and MCLK multiple; `mtk_dai_tdm_hw_params()` computes BCK/MCLK, programs `AFE_TDM_CON1/2`, and sets HDMI channel count; `mtk_dai_tdm_set_fmt()` translates ALSA DAIFMT into internal TDM mode/inversion state.
- Dependencies: clock helpers for APLL and MCK/BCK generation, GPIO request API, interconnection routing to `HDMI`, and ALSA DAI format callbacks.
- Integration role: acts as the multi-channel digital playback backend, reusing the HDMI MEMIF as source material and outputting via TDM pads.
- Risks: `get_tdm_id_by_name()` always returns `MT8192_DAI_TDM`, so name-based dispatch is currently hardcoded to one instance; `mtk_dai_tdm_hw_params()` warns on impossible BCK/MCLK relationships but mostly continues; `mtk_dai_tdm_cal_mclk()` return value is ignored in the default-MCLK path; `bck_invert` only sets the inversion bit and does not explicitly clear it when false.
- Study note: the code can pack fewer logical channels into wider TDM transport slots via `get_tdm_ch_per_sdata()` and explicit `AFE_TDM_CON2` channel-start mapping.
