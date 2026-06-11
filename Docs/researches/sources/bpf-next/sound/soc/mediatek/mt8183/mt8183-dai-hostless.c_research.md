# Research: sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-dai-hostless.c

Source group: `group-004365-efda45fa31a3`
Grouped report: `Docs/researches/groups/group-004365-efda45fa31a3_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-dai-hostless.c`
- Purpose: Hostless internal-audio DAI block for loopback and speech paths without CPU PCM clients.
- Important symbols/configuration: `mtk_dai_hostless_driver[]` exposes `"Hostless LPBK DAI"` and `"Hostless Speech DAI"`; `mtk_dai_hostless_routes[]` directly connect ADDA and PCM internal widgets.
- Dependencies: Relies entirely on pre-existing AFE DAPM widgets like `"ADDA_DL_CH1"`, `"PCM 1 Capture"`, and `"ADDA Capture"`.
- Integration role: Adds board-internal audio routes for modem/speech and loopback use cases while reusing the platform hardware caps from `afe->mtk_afe_hardware`.
- Risks: No per-link hardware programming exists here; correctness depends on other DAIs already establishing the underlying clocks and register modes.
- Study notes: Startup simply binds generic AFE runtime hardware params, which is a common pattern for hostless DAIs.
