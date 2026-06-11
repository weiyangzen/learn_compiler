# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-isp-video.h

Source group: `group-002211-69d26baa03f6`
Grouped report: `Docs/researches/groups/group-002211-69d26baa03f6_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-isp-video.h`
- Purpose: public interface for the ISP capture video-node module, with build-time stubs when `CONFIG_VIDEO_EXYNOS4_ISP_DMA_CAPTURE` is disabled.
- Important symbols: `fimc_isp_video_device_register()`, `fimc_isp_video_device_unregister()`, `fimc_isp_video_irq_handler()`.
- Dependencies/config: includes `fimc-isp.h`; behavior is entirely gated by `CONFIG_VIDEO_EXYNOS4_ISP_DMA_CAPTURE`.
- Integration role: lets the ISP subdevice code register/unregister the DMA capture node without carrying ifdefs at each call site.
- Risks: stubbed `register()` returns success even when the video node is absent, so callers must tolerate “feature compiled out” behavior.
- Study notes: this header is the seam between always-built ISP subdevice logic and optional DMA-capture support.
