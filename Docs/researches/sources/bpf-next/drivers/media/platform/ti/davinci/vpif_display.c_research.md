# Research: sources/bpf-next/drivers/media/platform/ti/davinci/vpif_display.c

Source group: `group-002219-8dc8ac96fcd6`
Grouped report: `Docs/researches/groups/group-002219-8dc8ac96fcd6_research.md`

## `sources/bpf-next/drivers/media/platform/ti/davinci/vpif_display.c`
- Purpose: V4L2 output frontend for DaVinci VPIF display channels. It handles vb2 output queues, output/standard/DV-timings ioctls, IRQ-driven display buffer retirement, and probe-time subdevice registration.
- Important symbols: vb2 ops (`vpif_start_streaming`, `vpif_stop_streaming`), ISR `vpif_channel_isr`, resolution/offset logic (`vpif_update_resolution`, `vpif_calculate_offsets`), output routing (`vpif_set_output`), and probe/registration path (`vpif_probe_complete`, `vpif_probe`).
- Dependencies: shared VPIF helpers and timing presets, display-specific platform data callbacks such as `set_clock`, V4L2 subdevice APIs, and optional I2C-created encoder/display subdevices.
- Integration role: userspace video-output device layered over the shared VPIF hardware core, programming VPIF channels 2/3 rather than capture channels 0/1.
- Risks: only planar `V4L2_PIX_FMT_YUV422P` is exposed; progressive/interlaced ISR sequencing mirrors capture fragility; probe requires platform data and has no DT notifier path like capture; buffer alignment checks depend on `ISALIGNED()` and precomputed field offsets.
- Study notes: the core hardware programming model is intentionally parallel to capture, but channel numbering and queue completion semantics are output-oriented.
