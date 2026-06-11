# Research: sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-hostless.c

Source group: `group-004366-e0cf0edb20ba`
Grouped report: `Docs/researches/groups/group-004366-e0cf0edb20ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-hostless.c`
- Purpose: defines hostless DAIs and pure-routing DAPM topology for internal loopback/FM/src/AAudio style paths that do not terminate at a normal CPU PCM memif.
- Important symbols: `mt8186_hostless_hardware`, `mtk_dai_hostless_routes[]`, `mtk_dai_hostless_startup()`, and the `mtk_dai_hostless_driver[]` array covering LPBK, FM, SRC, barge-in, UL-only, and AAudio paths.
- Dependencies: ALSA SoC core plus widgets/routes declared in other DAI files (`ADDA_DL_CH*`, `Connsys I2S`, `HW Gain`, `HW_SRC_*`, `I2S*`).
- Integration role: these DAIs expose internal audio pipelines as routable endpoints so userspace or machine topology can activate DSP-less paths entirely inside the AFE fabric.
- Risks: there is no extra trigger/hw_params logic beyond generic startup constraints, so correctness depends heavily on the surrounding DAPM graph and other DAI blocks being configured first; debugging hostless failures will mostly be route/power-state debugging, not stream-lifecycle debugging.
- Study notes: this file is almost entirely topology. The most useful reading strategy is to follow each named path family end-to-end: loopback, FM, SRC_1, SRC_Bargein, and AAudio.
