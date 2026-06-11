# Research: sources/bpf-next/sound/soc/sof/intel/hda-pcm.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda-pcm.c`
- Purpose/Integration: ALSA PCM frontend for Intel HDA SOF streams: translates hw_params into HDA stream format, allocates/configures host DMA via `hda_dsp_stream_hw_params()`, advertises/filters runtime capabilities, and bridges trigger/pointer/ack/close to the lower stream layer.
- Key symbols/deps/risks/study notes: `hda_dsp_get_mult_div()` and `hda_dsp_get_bits()` encode `SDnFMT`; module params `always_enable_dmi_l1`, `disable_rewinds`, and `force_pause_support` alter runtime flags and SPIB usage; `hda_dsp_pcm_open()` adds alignment, period-count, format, and period-time constraints based on chip generation and SOF PCM metadata. Risks: unknown sample rates/widths silently fall back, rewind disabling changes userspace behavior, pointer source switches between IPC and hardware position, and period-time constraints depend on firmware-reported burst metadata.
