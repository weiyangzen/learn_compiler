# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-m2m.c

Source group: `group-002211-69d26baa03f6`
Grouped report: `Docs/researches/groups/group-002211-69d26baa03f6_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-m2m.c`
- Purpose: memory-to-memory V4L2 device for the classic FIMC postprocessor, including m2m scheduling, vb2 queues, format/crop negotiation, and hardware kick-off.
- Important symbols: `fimc_m2m_job_finish()`, `fimc_device_run()`, `fimc_try_fmt_mplane()`, `fimc_m2m_s_fmt_mplane()`, selection handlers, `queue_init()`, `fimc_register_m2m_device()/unregister()`.
- Dependencies/config: built on `v4l2_m2m`, vb2 DMA-contig, generic FIMC core/frame/scaler helpers from `fimc-core.h`/`fimc-reg.h`, and runtime PM.
- Integration role: turns the FIMC block into a stateless queued transformer: source/destination buffers are prepared, hardware is reprogrammed when context params changed, then job completion feeds back into the v4l2-m2m scheduler.
- Risks: stream stop forcibly errors queued buffers after a shutdown wait; correct operation depends on `ctx->state & FIMC_PARAMS` being maintained whenever crop/compose/format/rotation changes occur.
- Study notes: format bounds depend on SoC variant limits and tiled-vs-linear layout; crop is on OUTPUT buffers and compose is on CAPTURE buffers, with inverted-crop quirk advertised on the video device.
