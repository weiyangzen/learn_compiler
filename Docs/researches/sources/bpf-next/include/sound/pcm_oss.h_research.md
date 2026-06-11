# Research: sources/bpf-next/include/sound/pcm_oss.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/pcm_oss.h`
- Internal data structures for PCM OSS emulation.
- Important symbols: `snd_pcm_oss_setup`, `snd_pcm_oss_runtime`, `snd_pcm_oss_file`, per-substream/stream/pcm wrappers.
- Dependencies: compiled into PCM core when OSS emulation is enabled.
- Integration role: stores translation state between OSS fragment/buffer semantics and native ALSA PCM runtime.
- Risks/study notes: many flags encode historical quirks (`buggyptr`, `partialfrag`, `nosilence`); this is mostly compatibility baggage but can still affect runtime behavior.
