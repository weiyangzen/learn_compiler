# Research: sources/bpf-next/drivers/staging/media/ipu3/ipu3.h

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3.h`
- Purpose: shared internal definitions for the IPU3 driver.
- Important symbols: queue/node IDs, size limits, `struct imgu_buffer`, `struct imgu_video_device`, `struct imgu_v4l2_subdev`, `struct imgu_media_pipe`, `struct imgu_device`, inline `imgu_bytesperline()`.
- Dependencies: V4L2/media types, `videobuf2-dma-sg`, PCI, `ipu3-css.h`.
- Integration role: centralizes the driver object graph used by both the V4L2 layer and the core/CSS layer.
- Risks: width/height maxima are policy-critical and used by format clamping; buffer/list ownership is split across V4L2, CSS, and IRQ paths, so these structs encode concurrency boundaries.
- Study notes: `IMGU_QUEUE_MASTER` and `IMGU_QUEUE_FIRST_INPUT` are key to understanding why one input frame drives a synchronized set of queue submissions.
