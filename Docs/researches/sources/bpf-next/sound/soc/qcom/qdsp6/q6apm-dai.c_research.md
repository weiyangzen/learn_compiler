# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6apm-dai.c

Source group: `group-004378-ba17b8ea4a73`
Grouped report: `Docs/researches/groups/group-004378-ba17b8ea4a73_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6apm-dai.c`
- Purpose: ALSA front-end DAI driver for the newer AudioReach/APM path, covering PCM playback/capture and compressed offload playback.
- Important symbols/config: `struct q6apm_dai_rtd`, `q6apm_dai_prepare()`, `q6apm_dai_ack()`, `event_handler()`, `event_handler_compr()`, `q6apm_dai_compr_set_params()`, and the PCM/compress hardware limit tables. `SID_MASK_DEFAULT` derives high address bits from the `iommus` DT entry.
- Dependencies: `q6apm.h` graph/memory APIs, ALSA PCM/compress APIs, DMA mapping, and AudioReach media-format helpers.
- Integration role: user-facing FE component that opens an APM graph per substream, maps the ring buffer into DSP-visible shared memory, pushes media format, allocates DSP fragment metadata, and drives read/write completions from graph callbacks.
- Risks: `q6apm_dai_prepare()` logs failure from `q6apm_graph_media_format_pcm()` but does not abort immediately; `q6apm_dai_compr_get_caps()` advertises MP3/AAC/FLAC/OPUS, but `q6apm_dai_compr_get_codec_caps()` only populates MP3 caps; `q6apm_dai_compr_open()` leaks the opened graph if `snd_dma_alloc_pages()` fails; playback queuing relies on `ack()` and `queue_ptr` math, so ALSA appl_ptr drift directly affects buffer submission.
- Study notes: the FE path is “graph-centric”: open graph in `open`, configure/start in `prepare`, kick playback via `ack`, and use asynchronous write/read-done callbacks to advance ALSA periods.
