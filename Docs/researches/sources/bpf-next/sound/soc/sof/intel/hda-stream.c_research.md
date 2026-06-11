# Research: sources/bpf-next/sound/soc/sof/intel/hda-stream.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda-stream.c`
- Purpose/Integration: Core HDA DMA stream engine shared by PCM, probes, trace, firmware/code-loader, and BPT paths: stream allocation, BDL construction, hw_params programming, start/stop/reset, IRQ servicing, position reporting, and generic data-stream prepare/cleanup.
- Key symbols/deps/risks/study notes: `hda_dsp_stream_setup_bdl()` and `hda_setup_bdle()` split SG buffers with optional 4K alignment and IOC policy; `_hda_dsp_stream_get/put()` manage `opened`, pair/link locking, and DMI L1 gating; `hda_dsp_stream_hw_params()` programs decoupling, reset, `SD_FORMAT`, `LVI`, BDLs, posbuf, interrupts, and playback FIFO size; threaded IRQ path signals ALSA periods, compressed fragment elapsed, or `completion` for non-audio transfers. Risks: stream ownership is stateful and concurrency-sensitive, pair mode changes release semantics, position-quirk selection materially changes pointer accuracy, and cleanup does not reset all software fields unless caller follows normal prepare/free lifecycle.
