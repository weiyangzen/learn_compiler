# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6asm-dai.c

Source group: `group-004378-ba17b8ea4a73`
Grouped report: `Docs/researches/groups/group-004378-ba17b8ea4a73_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6asm-dai.c`
- Purpose: ALSA FE DAI driver for the legacy ASM path, supporting PCM playback/capture plus compressed playback offload with more codec types than the APM FE.
- Important symbols/config: `struct q6asm_dai_rtd`, `Q6ASM_FEDAI_DRIVER()` template, `event_handler()`, `compress_event_handler()`, `q6asm_dai_prepare()`, `q6asm_dai_ack()`, `q6asm_dai_compr_set_params()`, and DT-driven `of_q6asm_parse_dai_data()`.
- Dependencies: `q6asm.h` session APIs, `q6routing.h` stream-routing hooks, ALSA PCM/compress core, DMA APIs, and `dt-bindings/sound/qcom,q6asm.h`.
- Integration role: instantiates up to eight multimedia FE DAIs, opens one `audio_client` per stream, configures ASM session format/routing, and streams buffers via async read/write completions.
- Risks: `q6asm_dai_hw_params()` has no rejecting `default` case, so unsupported PCM formats can leave `bits_per_sample` unset; several hw-constraint failures are logged but not always fatal in `open()`; `q6asm_dai_compr_get_caps()` advertises FLAC/WMA/ALAC/APE, but codec-specific caps are only returned for MP3; next-track gapless handling spans `trigger`, `set_metadata`, and event callbacks, making ordering-sensitive bugs likely.
- Study notes: unlike APM FE, the ASM FE must also register session routing through `q6routing_stream_open()` and uses a fixed DSP stream ID of 1 inside each allocated ASM session.
