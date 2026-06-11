# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-lite.c

Source group: `group-002211-69d26baa03f6`
Grouped report: `Docs/researches/groups/group-002211-69d26baa03f6_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-lite.c`
- Purpose: full FIMC-LITE driver: platform probe/remove, V4L2 subdevice + capture video-node creation, vb2 queue management, IRQ-driven DMA capture, crop/compose negotiation, and PM suspend/resume.
- Important symbols: `fimc_lite_formats[]`, `fimc_lite_find_format()`, streaming/vb2 callbacks, `flite_irq_handler()`, subdev pad ops, `fimc_lite_probe()`, PM callbacks, SoC-specific `fimc_lite_drvdata_*`.
- Dependencies/config: depends on `fimc-lite-reg.*` for MMIO, `media-dev.c` for pipeline open/close/stream calls, vb2 DMA-contig, OF matching, runtime PM, and graph-linked sensor discovery.
- Integration role: serves both as a standalone DMA capture endpoint and as a feeder into FIMC-IS via its ISP source pad; `out_path` switches behavior between video-node DMA and internal ISP forwarding.
- Risks: queueing and completion are split across `active_buf_q`/`pending_buf_q` under spinlock and IRQ context, so state-bit consistency is critical; `fimc_lite_streamon()` returns `0` even on some vb2 streamon failures after `goto err_p_stop`, which can hide errors; suspend/resume requeues buffers by calling `buffer_queue()` directly, so state assumptions matter.
- Study notes: cropping is sink-pad based and composing is video-node based because hardware cannot scale; raw Bayer output format is forced to match sensor input, while YUV permits some output format flexibility.
