# Research: sources/bpf-next/drivers/media/pci/tw68/tw68-video.c

Source group: `group-002176-c2606fb14a47`
Grouped report: `Docs/researches/groups/group-002176-c2606fb14a47_research.md`

## `sources/bpf-next/drivers/media/pci/tw68/tw68-video.c`
- Purpose: V4L2 capture implementation for TW68, including format negotiation, norm handling, scaling/cropping register programming, vb2 queue ops, and interrupt-driven buffer completion.
- Important symbols/config: format table `formats[]`; TV norm table `tvnorms[]`; scaling helper `tw68_set_scale`; DMA start `tw68_video_start_dma`; queue ops (`tw68_queue_setup`, `tw68_buf_prepare`, `tw68_buf_queue`, start/stop streaming); V4L2 controls and ioctls; exported helpers `tw68_set_tvnorm_hw`, `tw68_video_init1/2`, `tw68_irq_video_done`.
- Dependencies: vb2 DMA-SG, V4L2 controls/ioctls/events, RISC builder from `tw68-risc.c`, MMIO register helpers and tables from `tw68.h`.
- Integration role: owns the `/dev/video` node, translates user formats/fields into hardware scaler/DMA settings, prepares RISC programs per buffer, and completes buffers on `TW68_DMAPI`.
- Risks: `tw68_buf_prepare` allocates a new coherent RISC program every prepare without visibly freeing an earlier one first, so repeated prepares on the same buffer would leak until `buf_finish`; `tw68_start_streaming` assumes `dev->active` is non-empty; many `tw68_tvnorm` fields are defined but only the `format` bit is applied in `tw68_set_tvnorm_hw`, so most norm-specific tuning is unused in the visible subset.
- Study notes: scaling is computed from active region and delay values in `tvnorms[]`, with special handling for interlaced-vs-single-field height. Buffer completion is simple: on `DMAPI`, remove head of active list, timestamp, sequence, and mark done.
