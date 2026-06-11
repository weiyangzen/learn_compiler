# Research: sources/bpf-next/include/sound/soc-dai.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/soc-dai.h`
- Purpose: Digital Audio Interface API, constants, runtime structs, and callbacks.
- Important symbols/config: defines DAI format aliases, possible-format bitmaps, TDM idle modes, clock gating/polarity/provider encodings, `snd_soc_dai_ops`, `snd_soc_cdai_ops`, `snd_soc_dai_driver`, `snd_soc_dai_stream`, and runtime `snd_soc_dai`; exports configuration APIs for sysclk/pll/tdm/channel-map/format/mute/stream association and PCM/compress lifecycle.
- Dependencies/integration/risk: used by both CPU and codec DAIs and by core runtime orchestration. Study note: format/provider semantics are codec-relative and the header also introduces separate “possible format” bitmaps, so it is easy to mix literal `SND_SOC_DAIFMT_*` values with capability masks if not careful.
