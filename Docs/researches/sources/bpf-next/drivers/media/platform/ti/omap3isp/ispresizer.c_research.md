# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/ispresizer.c

Source group: `group-002222-bfb945dd41b3`
Grouped report: `Docs/researches/groups/group-002222-bfb945dd41b3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispresizer.c`
Purpose: implements the OMAP3 ISP resizer subdevice, including register programming, crop/scale math, V4L2 pad ops, media link setup, buffer-driven streaming, and ISR handling.

Important symbols/configuration: hard limits for input/output sizes and ES-revision-specific output widths; `filter_coefs` provides fixed 4-tap/7-tap coefficient tables; `resizer_calc_ratios()` is the core sizing algorithm that clamps output, derives `res->ratio`, and rewrites the active crop to satisfy TRM equations exactly; `resizer_adjust_bandwidth()` programs SBL request pacing from `pipe->l3_ick`, `pipe->max_rate`, and requested frame period.

Dependencies: Linux media/V4L2 subdev APIs, OMAP ISP register helpers (`isp_reg_*`), `isp_video` queueing helpers, `isp_pipeline` state, and register/mask definitions from `ispreg.h`. It assumes external helpers such as `omap3isp_pipeline_set_stream()`, `omap3isp_sbl_enable()`, and `omap3isp_video_buffer_next()`.

Integration role: this is the scaler block between ISP pads and memory/video nodes. It accepts either memory or VP/CCDC/preview input, exposes one sink and one source pad, owns two `isp_video` nodes for m2m operation, and updates hardware both on stream start and deferred from IRQ when crop changes are requested mid-stream.

Risks: the ratio/crop path is mathematically dense and revision-sensitive; mistakes here can silently alter crop or violate hardware limits. Streaming state is split across `res->state`, `pipe->state`, DMA queue flags, and `applycrop`, so ordering bugs around underrun/restart are plausible. Address/offset alignment is hardware-critical, especially in memory mode where `crop_offset` is split between base address and `IN_START`.

Study notes: focus first on `resizer_calc_ratios()`, then `resizer_set_crop_params()`, then ISR/buffer flow (`resizer_video_queue()`, `resizer_isr_buffer()`, `resizer_set_stream()`). Those three areas explain nearly all user-visible behavior.
