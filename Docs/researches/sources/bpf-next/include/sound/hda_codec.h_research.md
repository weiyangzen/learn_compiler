# Research: sources/bpf-next/include/sound/hda_codec.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/hda_codec.h`
- Primary legacy HD-audio codec API: defines `hda_bus`, `hda_codec`, PCM-facing `hda_pcm` / `hda_pcm_stream`, driver wrapper `hda_codec_driver`, and callback tables `hda_codec_ops` / `hda_pcm_ops`.
- Important symbols: codec-id helper macros (`HDA_CODEC_ID_*`), bus/codec list helpers, read/write wrappers over `snd_hdac_*`, pin/SPDIF/PCM helpers, power-management helpers, and optional DSP/patch-loader entry points gated by `CONFIG_SND_HDA_*`.
- Dependencies: ALSA core types (`snd_card`, `snd_pcm`, `snd_hwdep`, `snd_array`), generic HD-audio core from `hdaudio.h`, verb constants from `hda_verbs.h`, and regmap helpers from `hda_regmap.h`.
- Integration role: this is the bridge between generic HD-audio transport and vendor codec drivers; drivers fill `spec`, declare PCMs/controls, manage unsolicited events, and participate in bus reset/runtime PM flows.
- Risks/study notes: many state bits are concurrency-sensitive (`shutdown`, `cached_write`, PM flags, jack polling); feature availability changes materially with config options; `snd_hda_codec_write_sync()` intentionally uses read semantics, which is easy to misunderstand when auditing side effects.
