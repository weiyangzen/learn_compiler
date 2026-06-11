# Research: sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-dai-adda.c

Source group: `group-004368-51eae34d2f80`
Grouped report: `Docs/researches/groups/group-004368-51eae34d2f80_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-dai-adda.c`
- Purpose: implements the ADDA playback/capture DAI block, including MTKAIF receive calibration handling, ADDA DAPM graph, gain path selection, microphone-type switching, and per-stream sample-rate setup.
- Important symbols: `mt8188_adda_mtkaif_init()` programs protocol and per-channel delay based on cached MTKAIF calibration results; `mtk_dai_adda_priv` tracks whether hi-res clocks are required; `mtk_dai_da_configure()` and `mtk_dai_ad_configure()` write the core ADDA rate/mode registers; `mtk_dai_adda_hw_params()` flips the hi-res requirement based on `rate > 48000`.
- Dependencies: regmap, ALSA DAPM/DAI APIs, shared MTK ADDA helpers from `../common/mtk-dai-adda-common.h`, and the shared MTKAIF state in `afe_priv->mtkaif_params`.
- Integration role: registered via `mt8188_dai_adda_register()` into the sub-DAI list; exposes `"DL_SRC"` and `"UL_SRC"` DAIs and contributes DAPM widgets/routes/controls consumed by the final component.
- Risks: name-based lookup in `get_adda_priv_by_name()` uses `strstr()` on widget names, so a naming change can silently break hi-res clock gating. DMIC selection for ADDA capture comes from a single global `mtkaif_dmic_on` flag, not from per-stream configuration.
- Study notes: DAPM supplies sequence ADDA power-up carefully: AFE enable, playback/capture enable, MTKAIF config, then clock supplies. Post-powerdown paths intentionally sleep about 125 us to cover one 8 kHz frame period.
