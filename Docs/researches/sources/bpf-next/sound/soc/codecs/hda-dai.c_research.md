# Research: sources/bpf-next/sound/soc/codecs/hda-dai.c

Source group: `group-004287-b0d06e0e1245`
Grouped report: `Docs/researches/groups/group-004287-b0d06e0e1245_research.md`

## `sources/bpf-next/sound/soc/codecs/hda-dai.c`
- Generic ASoC DAI ops for HDA codec streams. It adapts `struct hda_pcm_stream` open/close/prepare/cleanup callbacks into the ASoC DAI lifecycle.
- `hda_codec_dai_startup()` and `hda_codec_dai_shutdown()` manage `snd_hda_codec_pcm_get/put()` around legacy stream ops. `hda_codec_dai_prepare()` computes HDA stream format words from ALSA runtime parameters and calls `snd_hda_codec_prepare()`.
- Integration role is shared glue exported as `snd_soc_hda_codec_dai_ops`, used by the dynamic HDA bridge in `hda.c`.
- Risks/study notes: this layer assumes DMA data has already been initialized with valid `hda_pcm_stream` pointers; failures are logged but not deeply contextualized beyond stream info.
