# Research: sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-dai-pcm.c

Source group: `group-004365-efda45fa31a3`
Grouped report: `Docs/researches/groups/group-004365-efda45fa31a3_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-dai-pcm.c`
- Purpose: PCM interface DAI block for modem-style serial links `"PCM 1"` and `"PCM 2"`.
- Important symbols/configuration: `mtk_dai_pcm_hw_params()` builds packed control words for `PCM_INTF_CON1` and `PCM2_INTF_CON`, selecting slave mode, PCM mode B, dual-mic TX, AFIFO path, and rate code; DAPM widgets expose playback mixers and modem-facing inputs/outputs (`"MD1_TO_AFE"`, `"AFE_TO_MD2"`).
- Dependencies: Uses `mt8183_rate_transform()` from the AFE core and interconnection IDs from `mt8183-interconnection.h`.
- Integration role: Provides the PCM BE DAIs consumed by hostless speech routes and by machine-driver links named `"PCM 1"`/`"PCM 2"`.
- Risks: Configuration is largely hardcoded; only sample rate is varied. If a board needs different clock polarity, master/slave mode, or PCM mode, this file has no runtime policy hook beyond hardcoded register composition.
- Study notes: `p->active || c->active` short-circuits reprogramming when either side is already active, preventing mid-stream register changes.
