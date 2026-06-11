# Research: sources/bpf-next/sound/soc/sof/intel/hda-probes.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda-probes.c`
- Purpose/Integration: Registers an SOF client named `hda-probes` that reuses HDA DMA streams for compressed probe capture/control rather than standard ALSA PCM streams.
- Key symbols/deps/risks/study notes: `hda_probes_compr_startup()/shutdown()` lease/release `hdac_ext_stream`s through `hda_dsp_stream_get/put`; `set_params()` hardcodes S32 LE bit depth and programs `format_val/bufsize/period_bytes`; `trigger()` and `pointer()` forward to shared HDA stream logic and compressed timestamps. Risks: assumes compressed runtime DMA buffer is valid, defaults to 32-bit samples because compressed params omit bit depth, and uses `dai->driver->capture.rates` for timestamp rate reporting, so mismatch in DAI descriptors would surface here.
