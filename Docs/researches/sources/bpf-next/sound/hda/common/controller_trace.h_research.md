# Research: sources/bpf-next/sound/hda/common/controller_trace.h

Source group: `group-004225-1708fd4c377c`
Grouped report: `Docs/researches/groups/group-004225-1708fd4c377c_research.md`

## `sources/bpf-next/sound/hda/common/controller_trace.h`
Tracepoint definition header for controller PCM operations and position reporting.

Important symbols:
- `TRACE_EVENT(azx_pcm_trigger)` records ALSA card number, stream index, and trigger command.
- `TRACE_EVENT(azx_get_position)` records card, stream index, byte position, and computed delay.
- `DECLARE_EVENT_CLASS(azx_pcm)` plus `DEFINE_EVENT()` instances cover `azx_pcm_open`, `azx_pcm_close`, `azx_pcm_hw_params`, and `azx_pcm_prepare`, all keyed by `stream_tag`.

Dependencies and integration:
- Included with `CREATE_TRACE_POINTS` from `controller.c`.
- Depends on `struct azx` and `struct azx_dev` shape from `hda_controller.h`.

Risks and study notes:
- Trace payload is intentionally small; it is useful for sequencing and tag/index correlation, not full hardware state.
- `TRACE_INCLUDE_PATH .` means include path assumptions matter if this file is moved.
