# Research: sources/bpf-next/drivers/media/platform/renesas/rcar-vin/rcar-dma.c

Source group: `group-002202-7d4f2e6b5ce8`
Grouped report: `Docs/researches/groups/group-002202-7d4f2e6b5ce8_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rcar-vin/rcar-dma.c`
- Purpose: VIN hardware programming, scaler/crop/composition logic, capture DMA slot management, interrupt handling, and VB2 streaming operations.
- Important symbols: `rvin_setup()` translates media-bus input plus requested pixel format into `VNMC/VNDMR/VNDMR2` programming; `rvin_capture_start()` / `rvin_capture_stop()` control hardware capture; `rvin_irq()` completes buffers and cycles 3 hardware slots; `rvin_start_streaming()` / `rvin_stop_streaming()` bridge VB2 and subdev streaming.
- Configuration/data: contains the full VIN register map and the large Gen2 scaler coefficient table. `HW_BUFFER_NUM` is 3 fixed hardware slots; scratch-buffer fallback keeps capture running when userspace underqueues.
- Dependencies/integration: depends on VB2 DMA-contig, V4L2 events, runtime PM, and upstream media subdevs. It calls back into `rvin_format_from_pixel()` and uses model flags/scaler hooks from `rvin_info`.
- Integration role: this is the execution core for frame capture. `rcar-core.c` builds topology; this file programs the engine and moves frames into userspace buffers.
- Risks: format validation is strict and cross-checks both bus code and userspace pixel format; unsupported scaling or field combinations fail at stream start. `rvin_start_streaming()` sets `vin->running = true` even if `rvin_capture_start()` fails, which is worth scrutiny. Scratch-buffer dropping avoids stalls but can hide throughput issues.
- Study notes: the most useful path is `vb2 start_streaming` → `rvin_start_streaming_vq()` → `rvin_start_streaming()` → `rvin_capture_start()` → `rvin_irq()`. For Gen3 routing, `rvin_set_channel_routing()` is the only place that writes `VNCSI_IFMD`.
