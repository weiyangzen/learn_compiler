# Research: sources/bpf-next/sound/soc/sof/amd/acp-pcm.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/acp-pcm.c`
- Purpose: AMD-specific PCM open/close/hw_params/pointer callbacks.
- Important symbols: `acp_pcm_open()`, `acp_pcm_close()`, `acp_pcm_hw_params()`, `acp_pcm_pointer()`.
- Dependencies: per-stream allocator/configurator from `acp-stream.c`, SOF PCM lookup helpers, IPC position reads.
- Integration role: binds an `acp_dsp_stream` to ALSA runtime, programs stream PTEs, exposes physical register window via `platform_params`, and publishes buffer size into scratch memory for firmware use.
- Risks/study notes: `acp_pcm_pointer()` returns 0 on lookup/read errors; `params` argument is unused beyond the signature.
