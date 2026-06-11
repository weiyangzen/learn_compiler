# Research: sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-stream.c

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-stream.c`
Purpose: generic DMA/video-node layer for `rkcif`, handling vb2 queue ops, ping-pong buffering, dummy-buffer fallback, format negotiation, link validation, runtime PM, and pipeline start/stop. Important symbols are `rkcif_stream_pingpong()`, `rkcif_stream_start_streaming()`, `rkcif_stream_stop_streaming()`, `rkcif_stream_register()`, and `rkcif_stream_find_output_fmt()`.

Dependencies/integration: backend-specific hooks (`queue_buffer`, `start_streaming`, `stop_streaming`) are injected by DVP/MIPI registration; interface subdev streaming is enabled via `v4l2_subdev_enable_streams()`. Risks/study notes: non-mplane userspace formats are expanded into multiple DMA component addresses manually, stop waits up to 1s for ISR-driven shutdown, and dummy-buffer size/address layout assumes planes are tightly stacked based on `bytesperline * height`.
