# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-core.h

Source group: `group-002210-34cd4b755750`
Grouped report: `Docs/researches/groups/group-002210-34cd4b755750_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-core.h`
Purpose: main internal interface for the FIMC driver family. Important symbols/configuration: device/context/frame/scaler/control structures, state bits for m2m and capture, format/color enums, queue helpers, and many small inline helpers (`ctx_get_frame()`, `fimc_capture_active()`, `fimc_get_alpha_mask()`, `fimc_jpeg_fourcc()`). Dependencies include V4L2/media/vb2 headers and `media/drv-intf/exynos-fimc.h`. Integration role: shared contract across `fimc-core.c`, `fimc-capture.c`, mem2mem code, and register code. Risks/study notes: many operational invariants are encoded as bitfields and inline helpers rather than types; `fimc_is_set_param_bit()`-style helpers are absent here, so FIMC and FIMC-IS have separate state models; some comments show legacy wording and may not match all current call sites.
