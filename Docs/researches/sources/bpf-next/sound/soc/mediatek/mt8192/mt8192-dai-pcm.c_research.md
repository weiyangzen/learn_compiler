# Research: sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-dai-pcm.c

Source group: `group-004371-27ea7cf99c5b`
Grouped report: `Docs/researches/groups/group-004371-27ea7cf99c5b_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-dai-pcm.c`
- Implements two PCM modem-style DAIs with dedicated playback/capture routing, simple enable supplies, and hw_params programming for `PCM_INTF_CON1` and `PCM2_INTF_CON`.
- Important symbols: the many `mtk_pcm_*_mix[]` tables model the modem/AFE interconnect topology; `mtk_dai_pcm_hw_params()` builds the register bitfields for PCM1 and PCM2 modes.
- Dependencies: shared rate-transform logic and interconnection IDs.
- Integration role: connects AFE streams to modem-facing PCM interfaces (`MD1_TO_AFE`, `MD2_TO_AFE`, `AFE_TO_MD1`, `AFE_TO_MD2`) and exposes them as ALSA DAIs.
- Risks: hw_params returns early if playback or capture widget is already active, so reconfiguration while active is silently skipped; both `mtk_pcm_en_event()` and `mtk_dai_pcm_hw_params()` log at `dev_info`, which may be noisy on normal stream activity.
- Study note: PCM1 and PCM2 differ materially in register layout and framing bits even though the ALSA-facing capabilities look similar.
