# Research: sources/bpf-next/sound/drivers/vx/vx_pcm.c

Source group: `group-004214-4c7f90a8a739`
Grouped report: `Docs/researches/groups/group-004214-4c7f90a8a739_research.md`

## `sources/bpf-next/sound/drivers/vx/vx_pcm.c`
- Purpose: PCM engine for VX cards, including DSP pipe allocation, format negotiation, playback/capture data movement, stream triggering, interrupt-driven buffer progression, and PCM device creation.
- Important symbols: pipe helpers (`vx_alloc_pipe()`, `vx_free_pipe()`, `vx_start_stream()`, `vx_stop_stream()`, `vx_toggle_pipe()`), playback/capture ops, `vx_pcm_update_intr()`, and `snd_vx_pcm_new()`.
- Dependencies/integration: built on RMH commands from `vx_cmd.h`, transport primitives from `vx_core.c`, monitoring hooks from `vx_mixer.c`, and clock handling from `vx_uer.c`; uses `vx_pseudo_dma_{read,write}` and DSP host-buffer queries.
- Risks/study notes: trigger/start paths can spin for up to `MAX_WAIT_FOR_DSP` with millisecond delays; capture update silently bails on transfer errors after disconnecting host mode; audio IDs are treated as stereo pairs (`device * 2`), so indexing assumptions matter across the whole VX stack.
