# Research: sources/bpf-next/drivers/media/platform/broadcom/bcm2835-unicam.c

Source group: `group-002182-97a4394f1639`
Grouped report: `Docs/researches/groups/group-002182-97a4394f1639_research.md`

## `sources/bpf-next/drivers/media/platform/broadcom/bcm2835-unicam.c`
- Purpose: full media-controller V4L2 driver for the Broadcom Unicam CSI-2/CCP2 receiver, exposing an internal bridge subdevice plus separate image and metadata capture nodes.
- Important symbols: `struct unicam_device` owns hardware, media graph, sensor link, PM, and per-node state; `struct unicam_node` models each capture node; `unicam_image_formats[]` and `unicam_meta_formats[]` encode supported bus/code/fourcc combinations including packed-vs-unpacked Bayer.
- Streaming flow: vb2 queues buffers per node; `unicam_start_streaming()` starts the media pipeline, determines participating nodes/lane count, and enables subdev streams; `unicam_start_rx()` programs lanes, packet IDs, packing, DMA, and interrupts; `unicam_isr()` handles frame start/end, timestamps, dummy-buffer fallback, and per-node completion.
- Media integration: internal subdev supports routing between one sink and two source pads, with active-state format/routing ops and stream enable/disable; async notifier binds the external sensor and creates immutable links; video nodes validate against subdev active formats.
- Dependencies: clock APIs, PM runtime, `mipi-csi2.h`, V4L2 async/media-controller APIs, vb2 DMA-contig, OF graph/fwnode parsing.
- Risks/study notes: buffer sequencing is intentionally complex because FE/FS/line interrupts can coincide; the dummy-buffer path is a visible workaround for a documented HW overrun bug. Metadata capture is optional, but the pipeline explicitly requires the image node. There is backward-compat handling for historical RGB24/BGR24 userspace mismatches, so format validation has compatibility quirks.
