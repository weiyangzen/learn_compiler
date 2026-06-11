# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-isp.c

Source group: `group-002211-69d26baa03f6`
Grouped report: `Docs/researches/groups/group-002211-69d26baa03f6_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-isp.c`
- Purpose: core FIMC-IS ISP subdevice implementation: format tables, pad ops, stream/power control, IRQ dispatch, and V4L2 control handling for ISP image-processing features.
- Important symbols: `fimc_isp_formats[]`, `fimc_isp_find_format()`, `fimc_isp_irq_handler()`, `fimc_isp_subdev_*` ops, `fimc_is_s_ctrl()`, `fimc_isp_subdev_create()/destroy()`.
- Dependencies/config: depends on firmware/hardware helpers from `fimc-is*.h` (`fimc_is_itf_*`, `__is_set_*`, `fimc_is_wait_event()`), on the optional capture node via `fimc-isp-video.h`, and on media-controller pad negotiation.
- Integration role: represents the ISP block as a subdevice with sink/source pads; it powers firmware, propagates active formats from sink to DMA/FIFO sources, and registers the ISP capture video node during `registered()`.
- Risks: several control paths are firmware protocol sensitive; `__ctrl_set_aewb_lock()` programs `ISP_AA_TARGET_AE` in both AE and AWB phases, which is suspicious from the visible code; stream/power sequencing relies on event bits and timeouts, so missed firmware events can stall userspace.
- Study notes: sink format includes CAC margins while source formats subtract them; the DMA source pad mirrors raw Bayer, while the FIFO source pad is forced to JPEG colorspace with `MEDIA_BUS_FMT_YUV10_1X30`.
