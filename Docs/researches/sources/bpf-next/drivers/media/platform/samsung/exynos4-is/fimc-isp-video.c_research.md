# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-isp-video.c

Source group: `group-002211-69d26baa03f6`
Grouped report: `Docs/researches/groups/group-002211-69d26baa03f6_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-isp-video.c`
- Purpose: V4L2/vb2 capture-node implementation for the FIMC-IS ISP DMA output path; it exposes `/dev/fimc-is-isp.capture`, negotiates pixel format, manages vb2 buffers, starts/stops ISP DMA streaming, and completes buffers from the ISP frame-done IRQ.
- Important symbols: `isp_video_capture_*` vb2 callbacks, `fimc_isp_video_irq_handler()`, `isp_video_streamon()/streamoff()`, `isp_video_reqbufs()`, `fimc_isp_video_device_register()/unregister()`, helper `__get_isp_dma2()` for `isp.dma2_output` parameter block.
- Dependencies/config: tightly coupled to `fimc_is` firmware parameter memory (`is_p_region->shared[]`, `is_dma_p_region`, `fimc_is_itf_s_param()`), Exynos media-pipeline helpers in `media-dev.c`, vb2 DMA-contig, and ISP format metadata from `fimc_isp_find_format()`.
- Integration role: bridges media-graph streaming to firmware-backed DMA capture; `streamon` starts the pipeline, queueing all requested buffers populates the firmware DMA address table, and IRQ completion updates vb2 plus hardware buffer mask bookkeeping.
- Risks: `reqbufs_count` allows up to `FIMC_ISP_REQ_BUFS_MAX` (32) while `video->buffers[]` is sized by `FIMC_ISP_MAX_BUFS` (4) in the header, so initial buffer registration can overrun local storage; buffer identity is deduplicated only by plane-0 DMA address; stop-path comments admit DMA-stop synchronization is incomplete.
- Study notes: follow the state bits `ST_ISP_VID_CAP_BUF_PREP`/`ST_ISP_VID_CAP_STREAMING`; the first phase only records all buffers and writes DMA addresses into shared firmware memory, the second phase only toggles buffer-mask bits for already-known buffers.
