# Research: sources/bpf-next/sound/soc/meson/meson-codec-glue.h

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/meson/meson-codec-glue.h`
Purpose: Header declaring the glue-data container and helper entry points for Meson codec glue devices. Important symbols: `struct meson_codec_glue_input { struct snd_soc_pcm_stream params; unsigned int fmt; }` and exported input/output helper prototypes. Integration role: contract between glue helpers and codec wrapper drivers. Study note: playback DMA data is repurposed as private storage for `meson_codec_glue_input`.
