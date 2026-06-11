# Research: sources/bpf-next/drivers/staging/media/imx/imx-media-fim.c

Source group: `group-003334-0dc19af80255`
Grouped report: `Docs/researches/groups/group-003334-0dc19af80255_research.md`

## `sources/bpf-next/drivers/staging/media/imx/imx-media-fim.c`
- Purpose: frame interval monitor utility attached to a subdevice; averages frame timing error and emits `V4L2_EVENT_IMX_FRAME_INTERVAL_ERROR` when deviation exceeds configured tolerance.
- Key symbols: `struct imx_media_fim` stores clustered V4L2 controls, current thresholds, averaging/skip counters, nominal frame interval in microseconds, and stream state. `frame_interval_monitor()` is the main averaging/error detector.
- Control model: controls cover enable, average window, skip count, min/max tolerance, and optional input-capture settings. `reset_fim()` snapshots either `cur` or pending control values, normalizes them, and resets counters.
- Streaming integration: `imx_media_fim_set_stream()` resets state and updates the nominal interval at stream-on; `imx_media_fim_eof_monitor()` feeds EOF timestamps unless input-capture mode is enabled. `imx_media_fim_add_controls()` merges FIM controls into an owning subdevice handler.
- Dependencies/integration: CSI uses it to expose controls and to monitor capture cadence from EOF IRQs. Event delivery is via `v4l2_subdev_notify_event()`, then forwarded to video nodes by common media-device code.
- Risks/study notes: the visible code only supports EOF-based measurement; input-capture support is partially modeled by controls/state but no capture-event producer is shown here. Tolerance-max disables itself when `<= tolerance_min`, which changes semantics silently.
