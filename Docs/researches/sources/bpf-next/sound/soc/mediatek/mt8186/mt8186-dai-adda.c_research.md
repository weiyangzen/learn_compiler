# Research: sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-adda.c

Source group: `group-004366-e0cf0edb20ba`
Grouped report: `Docs/researches/groups/group-004366-e0cf0edb20ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-adda.c`
- Purpose: ADDA and AP DMIC DAI implementation: playback/capture widgets, MTKAIF/AP-DMIC selection, GPIO/pad events, and ADDA register programming during `hw_params`.
- Important symbols: `struct mtk_afe_adda_priv` for cached UL/DL rates; DAPM supplies like `ADDA Enable`, `ADDA Playback Enable`, `ADDA Capture Enable`, `AUD_PAD_TOP`, `ADDA_MTKAIF_CFG`; `MTKAIF_DMIC Switch`; `mtk_dai_adda_hw_params()`.
- Dependencies: regmap, GPIO layer, ADDA-common helper transforms from `mtk-dai-adda-common.h`, interconnection register IDs, clock-supply widgets, and MTKAIF calibration state stored in `mt8186_afe_private`.
- Integration role: owns the analog codec-side AFE path. It ties memif/interconnection mixers to ADDA playback/capture endpoints and handles protocol-specific MTKAIF timing setup.
- Risks: `get_adda_priv_by_name()` depends on widget name prefixes, so renaming widgets can break rate-based conditional clock routing; GPIO request return values are ignored in event paths; the comment says “hires source from apll1” while the route actually binds `top_mux_audio_h` to `APLL2_W_NAME`, so either comment or routing intent is inconsistent.
- Study notes: the file shares one private state block between `ADDA` and `AP_DMIC`, so capture-side rate and mode behavior is intentionally coupled.
