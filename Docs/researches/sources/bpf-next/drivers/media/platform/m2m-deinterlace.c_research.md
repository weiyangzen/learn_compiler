# Research: sources/bpf-next/drivers/media/platform/m2m-deinterlace.c

Source group: `group-002186-0a832528f715`
Grouped report: `Docs/researches/groups/group-002186-0a832528f715_research.md`

## `sources/bpf-next/drivers/media/platform/m2m-deinterlace.c`
- Purpose: sample/simple V4L2 mem2mem deinterlacer implemented with DMAEngine interleaved transfers rather than dedicated video hardware.
- Important symbols: format table `formats[]` supports `YUV420` and `YUYV`; per-queue state in `struct deinterlace_q_data`; per-instance state in `struct deinterlace_ctx`; transfer construction in `deinterlace_issue_dma()`; scheduling via `v4l2_m2m` callbacks `deinterlace_device_run/job_ready/job_abort`.
- Dependencies: DMAEngine with `DMA_INTERLEAVE`, `v4l2_m2m`, `vb2_dma_contig`, platform device registration.
- Integration role: accepts sequential-field input (`SEQ_TB`/`SEQ_BT`) and produces either interlaced output or line-doubled progressive output by queueing a fixed sequence of DMA copies.
- Risks: `q_data` is file-global rather than per-context, so format/state is shared across all opens. `queue_init()` appears to assign `q_data[V4L2_M2M_SRC].field = V4L2_FIELD_INTERLACED_TB` when initializing the destination queue, likely a typo that leaves destination default field wrong. Multiple DMA submissions reuse one template object, so behavior depends on DMA engine consuming descriptors immediately.
- Study notes: this is useful as a DMAEngine/V4L2 mem2mem reference, but it has “test module” quality and visible concurrency limitations.
