# Research: sources/bpf-next/sound/soc/sof/intel/hda-trace.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda-trace.c`
- Purpose/Integration: Minimal wrapper that reserves one capture DMA stream for firmware DMA trace, prepares it with standard HDA stream programming, exposes stream tag to firmware, and triggers/releases it.
- Key symbols/deps/risks/study notes: `hda_dsp_trace_init()` grabs a capture stream with `SOF_HDA_STREAM_DMI_L1_COMPATIBLE`, stores it in `sof_intel_hda_dev::dtrace_stream`, and fills `sof_ipc_dma_trace_params_ext::stream_tag`; `hda_dsp_trace_prepare()` just sets `period_bytes=0`, `bufsize`, and delegates to `hda_dsp_stream_hw_params()`. Risks: only one reserved trace stream is tracked, release does not undo stream programming beyond `stream_put`, and failures must unwind both reserved stream state and IPC-visible tag.
