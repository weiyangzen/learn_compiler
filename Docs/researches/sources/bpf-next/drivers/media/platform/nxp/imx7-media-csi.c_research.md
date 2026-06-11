# Research: sources/bpf-next/drivers/media/platform/nxp/imx7-media-csi.c

Source group: `group-002193-b775997225d0`
Grouped report: `Docs/researches/groups/group-002193-b775997225d0_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx7-media-csi.c`

- Purpose: V4L2 capture CSI bridge/subdevice driver for i.MX6UL/i.MX7/i.MX8MQ CSI hardware, with a video-capture node backed by vb2 DMA-contig buffers.
- Important symbols: `struct imx7_csi` is the main device state; `pixel_formats[]` maps FourCC to supported media-bus codes and bits-per-pixel; `imx7_csi_configure()` programs the hardware based on source bus type and format; `imx7_csi_fast_track_buffer()` is a latency optimization that tries to replace dummy buffers immediately.
- Dependencies: V4L2 subdev/media-controller APIs, async notifier framework, vb2 DMA-contig, platform clock/IRQ/MMIO APIs, and upstream source subdevices discovered from firmware graph links.
- Integration role: sits between a sensor/receiver subdevice and a capture video node, validates bus-to-memory format compatibility, manages two hardware frame buffers plus an internal underrun buffer, and propagates streaming through media pipelines.
- Risks: the code contains subtle concurrency around buffer fast-tracking and IRQ timing, documented in comments but still easy to regress; `notify_complete()` and `imx7_csi_registered()` both call `v4l2_device_register_subdev_nodes()`, which makes registration ordering worth double-checking; format validation only checks YUV-vs-non-YUV class compatibility, not exact per-code equivalence on the capture node.
- Study notes: CSI-2 vs parallel input is determined dynamically during link validation; the hardware configuration has explicit special cases for RAW8/10/12/14 and YUV422 sample-packing modes; stream-off waits for a final EOF completion before disabling DMA/IRQ, which is central to clean buffer return behavior.
