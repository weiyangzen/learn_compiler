# Research: sources/bpf-next/drivers/media/platform/samsung/s3c-camif/camif-capture.c

Source group: `group-002212-580b42f2191d`
Grouped report: `Docs/researches/groups/group-002212-580b42f2191d_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s3c-camif/camif-capture.c`
- Purpose: V4L2/video-node side of the S3C CAMIF driver. It owns vb2 queueing, file operations, ioctls, controls, IRQ-driven buffer rotation, sensor power/stream state, and the CAMIF subdev pad ops for format/crop negotiation.
- Important symbols: `start_streaming`/`stop_streaming`, `s3c_camif_irq_handler`, `s3c_camif_vidioc_*`, `s3c_camif_streamon/off`, `camif_reinitialize`, `sensor_set_power`, `sensor_set_streaming`, `ST_VP_*` state bits, `camif_pipeline_validate`.
- Dependencies/integration: calls low-level register helpers from `camif-regs.c`, scaler/format helpers from `camif-core.c`, vb2 DMA-contig, media controller pipeline APIs, and a remote sensor subdev via `v4l2_subdev_call`. Video nodes and the CAMIF subdev are both configured here.
- Risks/study notes: state transitions are split across mutex and spinlock domains and rely on IRQ completion for orderly stop; timeout falls back to forced shutdown. DMA address derivation assumes one contiguous memory plane even for planar YUV. `__camif_try_compose()` is effectively unimplemented for s3c64xx. Pipeline validation only checks the sensor source format against cached CAMIF sink format, not the entire graph.
